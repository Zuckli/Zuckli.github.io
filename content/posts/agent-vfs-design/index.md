---
title: "为什么要给 Agent 设计一层 VFS：从隔离、遮蔽到沙箱投影的架构拆解"
date: 2026-11-04T14:34:40+08:00
lastmod: 2026-12-10T00:45:14+08:00
draft: false
tags: ["架构", "工作流"]
categories: ["拆解"]
description: "裸露宿主目录为什么撑不过多用户、主子 Agent 协作与代码沙箱场景？结合开源方案 AgentVFS，从 Mount Table、Overlay 遮蔽、HMAC 物理隔离到沙箱租约投影拆解整套架构设计。"
summary: "旧版文章只停留在概念演示。把整套思路做成开源项目 AgentVFS 后，真正棘手的边界才浮出水面：目录怎么遮蔽、主子会话怎么既隔离又共享、沙箱为什么绝不能直接 bind-mount，以及这套设计明确不承诺什么。"
comments: true
ShowToc: true
math: false
---

单人本地 Agent 读写文件几乎没有架构问题：给一个工作目录，接上 `readFile` 和 `writeFile`，模型就能跑通。

麻烦是从「生产级 Agent Harness」开始的。一个真实回合里，Agent 往往要同时碰五种寿命与权限完全不同的文件：只读的技能包和知识库、团队共享的正式资产、当前用户的私有草稿、主 Agent 与子 Agent 共用的临时演草纸，以及需要扔进 Bash / Python / Docker 沙箱执行的中间产物。如果直接把宿主机目录暴露给工具，或者让每个工具自己接一套存储 SDK，系统很快会在隔离、并发、误写和沙箱安全上一起裂开。

这篇文章旧版只用几十行 Python 做了概念验证，离真实工程太远。后来我把这套设计抽出来做成了一个独立的开源 TypeScript 方案 [**AgentVFS**](https://github.com/Zuckli/agentvfs)（v0.1.0，MIT 协议），重写这篇记录，想讲清楚一个更具体的问题：**当 AI Agent 需要同时跨越多个目录来源、多用户/多会话边界和不可信代码沙箱时，一层应用级 VFS 应该怎么划分职责、守住哪些安全不变量，又在哪里停手。**

## 五个结构性断层：裸露宿主目录为什么撑不过生产环境

把 Agent 的文件能力简单当成「封装几个路径读写函数」，在单用户脚本里看不出毛病。一旦系统进入多租户、多工具、带代码执行沙箱的阶段，五个问题会同时撞在一起：

1. **多源目录割裂**。团队只读手册、个人工作草稿、会话临时日志、外部结构化知识源分布在完全不同的物理路径甚至异构服务里。没有统一逻辑树，系统提示词只能硬编码一堆路径约定，模型还要在不同工具之间自己拼接地址。
2. **隔离与共享互相拧巴**。同一工作空间内，Alice 和 Bob 的私有草稿绝对不能互相串读；但主 Agent 派生的子 Agent，又必须能无缝读写父会话的 `.session/` 临时区。单靠一个 `workspaceId` 分目录解决不了这组矛盾。
3. **误写正式资产与静默覆盖**。模型拿到可写权限后，很容易顺手把共享规范改成草稿；并行工具调用或多个回合同时修改同一个文件时，后写者会在毫无察觉的情况下直接覆盖前写者。
4. **沙箱直挂宿主目录风险失控**。把多租户存储卷直接 bind-mount 进 Bash / Python / Docker 容器，会立刻引出四类事故：命令越权遍历兄弟租户目录、不可信代码在工作区放下软链接或硬链接偷渡宿主机文件、脚本中途崩盘留下半截脏文件污染正式目录，以及容器回写撞翻并发修改。
5. **跨框架重复造轮子**。同样的路径规范化、分页防爆上下文、MIME 嗅探、乐观锁和错误自愈，在 Vercel AI SDK、Mastra、Pi、OpenAI Function Calling 和 MCP Server 之间被反复抄写，语义越写越漂。

常见替代方案各自补了一块，但都在关键位置卡住：

| 方案 | 能解决什么 | 撑不住的地方 |
| --- | --- | --- |
| 直接暴露宿主目录 | 零抽象成本，本地 POSIX 性能最高 | 无多源融合、无租户/会话分层、直挂沙箱极易越权和逃逸 |
| 单一云存储 API（如 S3/OSS） | 对象持久化和基础权限隔离 | 缺乏目录遮蔽与会话演草纸语义；代码沙箱无法直接跑 POSIX 命令 |
| OS 内核级 FUSE / NFS 挂载 | 进程透明访问，老脚本零改动 | 依赖 macFUSE 或容器 `CAP_SYS_ADMIN`；透明写盘与显式 CAS / 失败留草稿天然冲突 |
| **应用层 Plan 9 风格 VFS** | 统一逻辑树、按上下文隔离、显式 CAS 与沙箱投影 | 引入一层内核与物化成本，需要明确能力矩阵和适用边界 |

放弃 OS 级 FUSE 是整个架构里最早做出的否决。在云原生无特权容器环境里，要 `CAP_SYS_ADMIN` 几乎等于把运维门禁锁死；更重要的是，FUSE 追求的是「像本地磁盘一样透明落盘」，而 Agent 沙箱真正需要的是**不透明的审查闸门**——脚本跑崩了不要污染正式文件，但报错日志要留下来给下一轮排查，正式回写必须全量核对版本后原子提交。这两件事在内核文件系统语义里极难表达，放到应用层反而很干净。

## 把文件能力拆成四层：Plan 9 命名空间、OverlayFS 与嵌入式内核

这套架构的核心直觉借用了操作系统里两个已经验证过几十年的思路：

- **Plan 9 的 per-process 命名空间**[1]：不同主体看到的不是同一张全局物理磁盘，而是按当前身份和会话上下文动态拼出来的专属逻辑目录树。
- **Linux OverlayFS 的分层遮蔽**[2]：同一前缀下可以把可写私有层叠在只读共享层之上，读时优先命中上层，列举时合并去重，写策略按层约束。

实现形态上，我在「独立 HTTP 控制面服务」和「嵌入式模块化库 + 薄 MCP Server」之间选了后者。早期如果直接造一套强依赖数据库和鉴权网关的独立 Daemon，工程重心会被运维基础设施吃掉；把内核做成零第三方依赖的 TypeScript 包，既能 `npm install agentvfs` 一分钟嵌入现有 Node.js Agent Harness，又能套一层极薄的 MCP Server 给 Python / Claude Code / Cursor 跨语言接入，等真正需要多 Pod 共享视图时再在外部包一层 HTTP 控制面也不迟。

![AgentVFS 四层单向依赖架构](fig-architecture.svg)

*图 1：把命名空间语义、存储隔离、沙箱投影与框架适配彻底切开，依赖关系严格单向。*

在 [AgentVFS](https://github.com/Zuckli/agentvfs) 仓库里，这四层拆成了 6 个严格单向 DAG 的包（源码合计 27 个 `.ts` 文件、6,607 行）：

| 包名 | 源码规模 | 运行时依赖 | 职责边界 |
| --- | --- | --- | --- |
| `@agentvfs/core` | 9 文件 / 2,694 行 | **0 第三方依赖** | 路径规范化、Mount Table、Overlay、隐藏挂载、`AccessContext` / `AccessPolicy`、`vfs1:` `stableId`、ETag CAS、`Glob`/`Grep`、`VfsProvider` SPI、`MemoryProvider` |
| `@agentvfs/provider-fs` | 5 文件 / 1,508 行 | **0 第三方依赖** | `LocalDirProvider`、`ScopedLocalDirProvider`（HMAC 分桶隔离 + 配额 + `cloneScope` + TTL GC）、`createAgentWorkspaceVfs` 预设 |
| `@agentvfs/sandbox` | 4 文件 / 1,240 行 | **0 第三方依赖** | `SandboxViewManager`（`agentvfs-sandbox.v1` 五步租约投影协议）、`MemoryLeaseStore` / `FileLeaseStore` |
| `@agentvfs/tools` | 4 文件 / 672 行 | `zod` | 8 个标准 LLM 工具、宿主机路径脱敏、错误自愈提示，以及 Vercel AI SDK / Mastra / Pi / OpenAI 四套薄适配器 |
| `@agentvfs/mcp` | 4 文件 / 489 行 | `@modelcontextprotocol/sdk`、`zod` | `stdio` 与无状态 `Streamable HTTP` MCP Server、JSON 配置驱动 CLI |
| `agentvfs` | 1 文件 / 4 行 | 伞包 | 统一 re-export `core` + `provider-fs` + `sandbox` + `tools` |

核心三包坚持零第三方运行时依赖，只用 Node.js `>=22` 标准库（`node:fs/promises`、`node:crypto`、`node:path`），目的是让底层安全边界与协议契约足够薄、足够可审计，不会因为上游某个重型 SDK 升级而把 VFS 内核拖进依赖地狱。

## 挂成一棵树还不够：Overlay 遮蔽、隐藏挂载与显式 Promote

只把路径映射成一张平面键值表，最多解决「换个短名字」的问题。真实工作空间里，文件的可见性、写入权限和发布流向各不相同：草稿写进根目录会把列表塞满临时文件；共享文档允许读取但绝不能让模型随手 `Edit` 覆盖；外部只读目录挂在 `sources/catalog` 下，又不想为了列根目录而在物理磁盘上提前建一堆空壳目录 `sources/`。

`@agentvfs/core` 中的 `VirtualFileSystem` 维护一张按前缀长度降序排列的 Mount Table，提供两种挂载原语：

- **Direct Mount**：把一个前缀（如 `skills`、`.session`、`sources/catalog`）映射到单个 `VfsProvider`。如果某个挂载点挂在多层子路径（例如 `sources/kb`），列举根目录时内核会自动合成中间虚拟目录节点 `sources/`，物理盘上不留任何空目录。
- **Overlay Mount**：把同一前缀（通常是根 `""`）映射到按优先级排列的多层 `[upper, ..., lower]`。`read` / `stat` 从上往下命中第一层（上层遮蔽下层），`list` 跨层合并并按 `logicalPath` 去重。

针对「中间草稿污染目录树」的问题，挂载点支持 `hidden: true`。把 `.session` 设为隐藏挂载后，根目录的 `LS`、`Glob`、`Grep` 默认完全跳过它，Agent 看到的是清爽的业务目录树；但一旦显式指定路径（`path: ".session"` 或模式 `.session/**/*.md`），内核又会精准路由进去。

写入时最容易踩的坑是**把「读到只读文件」和「往同名路径写」混成一种默认行为**。因此 Overlay 显式提供三种 `writePolicy`：

| `writePolicy` | 修改已存在文件时的行为 | 适用场景 |
| --- | --- | --- |
| `edit-in-place-or-upper`（默认） | 命中可写层就地带 ETag CAS 修改；命中只读下层直接抛 `VFS_READONLY` | 需要明确区分「个人草稿」与「受保护共享资产」，拒绝静默分叉 |
| `copy-on-write` | 命中只读下层时，校验下层 ETag 后把新版本写入最上层可写层，原件不动 | 允许每个用户基于团队基线做个人覆写（shadowing） |
| `upper-only` | 只允许改已存在于最上层的文件，下层文件一律拒写 | 严格隔离基线与增量层 |

**把「只读」和「可发布」拆成两个开关**，是另一个落地后才发现绕不开的设计。在真实任务里，模型经常要在 `.session/` 里生成图表 PNG，或在私有层磨好 `proposal.md`，经策略或用户确认后正式发布到团队 `shared/` 层。如果把 `shared/` 设成可写，模型随时可能误改团队文件；如果完全只读，每次发布又只能绕开 VFS 写一套特例代码。

AgentVFS 把配置拆成两个正交布尔位：**`readonly: true, promoteTarget: true`**。常规 `Write` / `Edit` / `MultiEdit` 碰到该层一律被 `VFS_READONLY` 拦下，只有显式调用 `vfs.promote(...)`（工具层对应 `Promote`）才允许跨挂载点或跨层发布。`promote` 自带两道护栏：支持传入 `expectedTargetEtag` 做目标层 CAS 乐观锁；开启 `deleteSource: true` 时，只有在源文件的 `etag` 未被并发修改的情况下才会删除源文件，否则保留源并在回执里如实返回 `sourceDeleted: false`。而且它直接拷贝底层字节流，像 PNG 图表这类二进制产物可以直接从 `.session/chart.png` 晋升到 `shared` 层的 `reports/chart.png`，完全不经过模型上下文。

通过开箱预设 `createAgentWorkspaceVfs`，80% 的典型工作空间拓扑十几行就能装起来：

```ts
import { createAgentWorkspaceVfs, LocalDirProvider } from 'agentvfs';

const { vfs } = createAgentWorkspaceVfs({
  privateSalt: process.env.AGENTVFS_SALT!,
  scratch: { rootDir: './data/scratch' },                           // 隐藏 .session/
  privateLayer: { rootDir: './data/private', scopeBy: 'actor-scope' }, // 上层私有隔离
  sharedLayer: { rootDir: './data/shared', writable: false, allowPromote: true }, // 下层受保护
  extraMounts: [
    {
      id: 'skills',
      prefix: 'skills',
      provider: new LocalDirProvider({ id: 'skills', rootDir: './data/skills', readonly: true }),
      readonly: true,
    },
  ],
});
```

这套分层解决的是**命名空间规则与写入闸门**。它并不替底层存储提供持久化或跨后端原子事务——如果某层用的是 `MemoryProvider`，进程重启照样清空。

## 身份留在宿主侧：HMAC 物理隔离与跨 Scope 只读 Grant

所有文件操作里最危险的捷径，是把 `workspaceId`、`userId` 或宿主机绝对路径塞进工具参数，或者指望系统提示词叮嘱模型「不要读别人的目录」。提示词注入随时可以绕开约束，工具参数里只要出现物理路径，迟早会出现 `../` 逃逸或在报错消息里把宿主机目录结构泄给模型。

AgentVFS 的硬性边界是**宿主主权**：模型全程只能传相对 POSIX 逻辑路径（禁止前导 `/`、`..`、空段、`\`、`\0` 或 Windows 盘符）或不透明 `stableId`；代表身份与隔离边界的 `AccessContext` 只能由宿主 Harness 在调用前构造并注入：

```ts
export interface AccessContext {
  workspaceId: string;
  principal: { kind: 'user' | 'agent' | 'service'; id: string };
  tenantId?: string;
  scopeId?: string | null;       // 项目 / 任务子域
  sessionId?: string;
  rootSessionId?: string;        // 主子 Agent 共享 .session/ 的根会话键
  grants?: readonly string[];    // 宿主显式签发的跨作用域只读 stableId 白名单
}
```

![一棵逻辑目录树背后的四层物理现实](fig-overlay-isolation.svg)

*图 2：模型只面对一棵逻辑树；不同挂载点按各自隔离策略映射到互不干扰的物理目录或异构数据源。*

**用加盐 HMAC 同时解开「人要隔离」与「主子要共享」。** `@agentvfs/provider-fs` 里的 `ScopedLocalDirProvider` 按 `scopeBy` 策略把 `AccessContext` 映射成确定性的物理隔离目录，并用 `privateSalt` 做 HMAC-SHA256（截取 32 位 hex）彻底消除磁盘路径中的原始用户 ID：

- `privateLayer` 走 `scopeBy: 'actor-scope'` → `<root>/<hmac(workspaceId:actorId)>/<scopeId>/files/`。Alice 和 Bob 即使在同一个工作空间、同一个任务域，落盘位置也是两个完全隔离的 HMAC 桶；宿主的 `meta.json`（记录 `createdAt`、`lastAccessedAt`、`closedAt`）放在与 `files/` 平级的外侧，Agent 永远够不到宿主元数据。
- `scratch`（`.session/`）走 `scopeBy: 'root-session'` → `<root>/<hmac(workspaceId)>/<hmac(rootSessionId)>/files/`。主 Agent 派生子 Agent 时，虽然子 Agent 的 `principal.id` 和 `sessionId` 都变了，但只要继承同一个 `rootSessionId`，双方天然共用同一份 `.session/` 演草纸，同时依然与其他用户、其他根会话完全隔离。

围绕长周期运行，`ScopedLocalDirProvider` 还补齐了三项容易被忽略的运维原语：按作用域限额（默认总量 `256 MiB`、`1,000` 文件、单文件 `50 MiB`）、用于对话分支的 `cloneScope(fromCtx, toCtx)`，以及区分活跃与已关闭状态的双速 TTL 回收 `gcExpiredScopes`（默认空闲 7 天过期、调用 `markScopeClosed` 标记关闭后缩短到 24 小时回收）。

**跨 Scope 引用走不透明 `stableId` 与单文件只读 Grant。** 业务里常有一个棘手场景：Alice 在 `scope-a` 产出一份调研计划，之后在 `scope-b` 开启新任务，需要参考那份文档，但又不想把整个 `scope-a` 目录全部暴露给 `scope-b`。

每个经过 VFS 解析的节点都会带一个不透明的 `stableId`（格式 `vfs1:<base64url(JSON({ m, p, l?, f?, o?, s? }))>`），编码了挂载点、层级、相对路径以及归属 `ownerId` 和 `scopeId`。宿主只需把目标文件的 `stableId` 放进新上下文的 `ctx.grants`，内核就会放行 `resolveById` / `read` 操作，同时强制锁死三条底线：

1. **严格只读**：任何尝试通过 `fileId` 写入或覆盖授权文件的操作一律返回 `VFS_PERMISSION_DENIED`。
2. **仅限同 owner**：必须校验 `stableId` 中的归属者与当前 `ctx.principal.id` 一致，Bob 即使拿到了 Alice 的 `stableId` 字符串也无法冒用。
3. **不扩散列举权限**：`scope-b` 的 `LS` / `Glob` 依然看不见 `scope-a` 里的其他文件。

配合组合式 `AccessPolicy`（`composeAccessPolicies` 实行单调拒绝，任一策略拒绝即拦截，例如全局屏蔽 `.env`），以及底层 `fs-safe.ts` 的本地文件防线——逐段 `lstat` + `realpath` 校验、读文件强制 `O_RDONLY | O_NOFOLLOW`、写文件先在同目录建 `.agentvfs-tmp-<uuid>`（`O_CREAT | O_EXCL | O_WRONLY | O_NOFOLLOW`，权限 `0o600`）写完 `sync` 后再次 `lstat` 复查目标再原子 `rename`，整条本地访问链路把路径穿越和软链接逃逸堵死在每一次系统调用前。

需要说明的是，这层隔离约束的是所有经过 VFS 的访问与落盘布局；如果宿主进程自己把真实目录路径直接塞进一个不设防的 Shell，单靠应用层类库拦不住绕过它的原生进程——这也正是下一节沙箱视图投影存在的理由。

## 绝不 bind-mount 宿主目录：沙箱视图投影的五步租约闭环

一旦 Agent 要执行 Python 分析表格或跑构建脚本，代码需要的是原生 POSIX 目录，不可能把每一条 `open()`/`read()` 都改成 RPC。但如果直接把多租户存储目录 bind-mount 进容器，哪怕只挂了一个用户目录，仍然躲不开四个雷：

- 不可信代码在工作目录里创建一个指向 `/etc/passwd` 的软链接，或者对只读输入建一个硬链接，等宿主把工作目录「同步回正式库」时，宿主就亲手把机密文件读进了用户空间；
- 脚本跑了一半崩溃退出，半成品已经直接覆盖掉正式文件；
- 两个并发任务同时跑在同一个目录里，互相踩文件，或者一个已经超时的旧容器在下一轮开始后迟到落盘；
- 如果为了防脏数据而在脚本退出码非 0 时把整个沙箱目录一删了之，脚本写进 `.session/debug.log` 的堆栈和中间调试产物也跟着蒸发了，下一轮 Agent 根本不知道上次死在哪一步。

`@agentvfs/sandbox` 里的 `SandboxViewManager` 把不可信代码和真实 VFS 彻底隔开，走一套确定性的五步租约协议（`agentvfs-sandbox.v1`）：`prepareView → 沙箱执行 → diffView → commitView → releaseView (+ gcViews)`。

![沙箱视图投影五步闭环与双通道原子回写](fig-sandbox-lifecycle.svg)

*图 3：执行环境永远只碰带租约的物化视图；回写阶段把 `.session/` 排查草稿与正式文件走成两条严格分离的通道。*

整套协议里有三个工程细节最值钱：

**1. `split-ro-work` 双目录物化与默认预算**。默认模式把选中的文件（或当前上下文可见文件，默认上限 512 个文件 / `128 MiB` 总量，物化并发上限 16）分别落到 `sourceDir`（文件权限 `0o400`，供 Docker / K8s 容器以 `:ro` 只读挂载）和 `workDir`（含可写工作区与 `.session/`，权限 `0o600`，挂为 `:rw`），并在 `LeaseStore` 记录每个文件的 SHA-256 基线清单。对于不方便拆双挂载的本地子进程，也兼容 `single-work` 模式。

**2. 租约互斥与 `generation` 目录的热复用 / 异常轮转**。每次 `prepareView` 会基于 `(workspaceId, tenantId, principal, scopeId, rootSessionId, sorted grants)` 计算 `identityHash` 和确定性的 `viewId`，并在 `LeaseStore` 加锁：

- 如果同一个 `viewId` 已经持有未释放且未过期的租约，并发 `prepareView` 立刻抛 `VFS_VIEW_BUSY`，绝不让两轮任务踩进同一份工作区；
- 正常执行完走干净 `releaseView` 后，下次复用同一个 `viewId`（`reuseReleasedGeneration: true`）会**保留外层 `generation` 目录 inode 不变**，只清空内部内容再迁入新文件——这是专门为 Kubernetes Warm Pod 预挂载 subPath 留的口子，避免删重建目录触发 NFS stale file handle；
- 反之，如果上次租约**没有正常释放而是超时过期**（意味着沙箱可能卡死或失联），`prepareView` 强制轮转到一个全新 UUID 的 `generation` 目录。哪怕卡死的旧容器 30 秒后突然醒过来往旧目录狂写，也彻底摸不到新租约的视图。

**3. `commitView` 的双通道回写与两阶段全有或全无预检**。提交阶段首先用当前实时 `ctx` 重算 `identityHash` 并复检权限——哪怕租约还没到期，只要这期间某个跨 Scope `grant` 被宿主撤销，提交立刻被 `VFS_PERMISSION_DENIED` 拦下。通过鉴权后，回写分两条通道执行：

- **通道 A（`.session/` 草稿自动增量同步）**：只要 `retainOnFailure` 为 `true`（默认开启），哪怕脚本 `commandExitCode !== 0`，沙箱里新写或修改的 `.session/debug.log` 仍会回写到持久层，让下一轮 Agent 接着报错现场继续修。同时针对删除操作加了并发保护：如果沙箱删了一个旧草稿，提交前会对比持久层当前内容的 SHA-256 是否仍等于基线；若这期间另一个并发回合改写了这个草稿，就跳过删除并记录在 `skippedConcurrentDeletes` 里。
- **通道 B（正式 `paths` 两阶段 All-or-Nothing 回写）**：非 0 退出码传入任何正式路径直接拒绝；`paths` 里混入 `.session/` 前缀直接抛 `VFS_INVALID_PATH` 阻断草稿误发布。真正写回前，阶段 1 会对所有目标文件做**全量预检并冻结字节到内存**：逐段无软链校验、`O_RDONLY | O_NOFOLLOW` 打开、校验 `isFile()` 且 **`nlink === 1`**（把硬链接偷渡拦截为 `VFS_HARDLINK_FORBIDDEN`）、检查单文件与总字节预算、读前后比对 `stat.size` 与 `stat.mtimeMs` 防并发篡改（`VFS_CONTENT_CHANGED`）、拦下只读层文件（`VFS_READONLY`），并实时查询底层 `etag` 比对物化基线（冲突则 `VFS_ETAG_CONFLICT`）。只要队列里任意一个文件没过预检，整个批次立刻中止，**零字节写入正式层**；全部通过后阶段 2 才统一落盘。

这个设计的边界同样要说透：默认预算（512 文件 / `128 MiB`）决定了它服务的是「任务级工作视图」，而不是把几个 TB 的数据集往容器里硬拷；更重要的是，`@agentvfs/sandbox` 负责的是**隔离视图与安全回写协议**，它本身不提供 OS 内核或容器隔离——不可信代码仍必须运行在 Docker、microVM、K8s Pod 或 OS 沙箱进程里。

## 工具、能力矩阵与 MCP：把异构后端和错误自愈收进同一层

**先用 `ProviderCapabilities` 承认后端差异。** 旧版文章里有一句我认为仍然成立的判断：统一接口不能假装所有后端能力一样。对象存储查元数据不该把整份大文件拉下来，HTTP 知识库本来就只读，内存字典也不需要假装支持原生分布式锁。

`@agentvfs/core` 把 `VfsProvider` SPI 做成 3 个必填方法（`stat`、`list`、`read`）加 4 个可选方法（`readPrefix`、`write`、`delete`、`resolveById`），再配一张 9 项显式能力矩阵 `ProviderCapabilities`（`read`、`write`、`delete`、`list`、`metadataOnly`、`byteRange`、`cas`、`binary`、`directories`）。后端如实声明自己支持什么，内核和工具层就能在执行前拦住越界调用，不会把奇怪的运行时报错甩给模型。

也正因为命名空间语义全部沉淀在内核里，接一个全新异构源的成本非常低。仓库里的 `examples/03-custom-virtual-provider/run.ts` 用约 90 行核心代码写了一个只读的 `VirtualCatalogProvider`，把结构化知识记录投影成 `sources/catalog/<team>/<id>.md` 挂进 VFS，不用写任何额外工具，它就能和本地内存笔记一起响应同一条跨源 `Glob("**/*.md")` 和 `Grep("99\\.95%|pricing")`。

**面向 LLM 的 8 个工具，每个防呆设计都对应一个常见失误。** `@agentvfs/tools` 在内核之上只暴露 8 个标准工具：`LS`、`Read`、`Write`、`Edit`、`MultiEdit`、`Glob`、`Grep`、`Promote`。这里面真正省钱、防翻车的不是方法名，而是几条针对模型习惯做的细节约束：

- **`Read` 的上下文预算与条件读**：默认 1-based 按行分页（2,000 行上限），内置魔数嗅探区分 UTF-8 文本、常见位图（PNG/JPEG/WebP/GIF）与不可读二进制；支持 `metadata_only` 和 `if_version`——模型把上次拿到的 `etag` 传回来，文件未变时直接返回 `kind: 'unchanged'`，省掉反复重读大文件的 Token。
- **`Write` 强制 `etag` 契约**：新建文件必须显式传 JSON `null`（`etag: null`），覆盖已有文件必须先 `Read` 拿到准确 `etag`。这一条把模型「没读就直接覆写把人原文件清零」的事故率打掉了大半。
- **`Edit` 与 `MultiEdit` 的唯一匹配与原子批改**：`Edit` 默认要求 `old_string` 全局唯一匹配（命中多处直接报错提示补上下文或显式设 `replace_all: true`）；`MultiEdit` 在单次 `etag` CAS 下按顺序应用多处编辑，中间任意一处匹配失败整次不落盘。
- **`Grep` 的扫描熔断**：默认单文件上限 `4 MiB`、总扫描预算 `32 MiB`，自动跳过二进制与超限文件并把跳过清单填进 `skipped`，避免一次宽泛正则把大文件读爆内存。
- **21 个固定错误码 + 路径脱敏 + 自愈提示**：所有工具异常统一收口为 `{ ok: false, error: { code, message, retryable, hint } }`，`scrubHostPaths` 用正则剥离任何意外出现的宿主机绝对路径，而 `DEFAULT_HINTS` 直接告诉模型下一步该怎么修正（例如撞上 `VFS_ETAG_CONFLICT` 提示先重新 `Read` 再重试）。

为了避免在各个 Agent 框架之间重复实现这套语义，`@agentvfs/tools` 用不到 160 行薄适配函数同时输出 **Vercel AI SDK**（兼容 v4 `parameters` 与 v5 `inputSchema`）、**Mastra**、**Pi / EvoCrew** 和 **OpenAI Function Calling** 四种工具形态，且不引入任何一个框架重包依赖；`@agentvfs/mcp` 则直接复用同一个 `createVfsToolset`，同时提供 `stdio`（配一份 JSON 文件即可把多个本地目录合并挂给 Claude Code / Cursor）和无状态 `Streamable HTTP`（每个请求独立经过 `authenticateRequest(req)` 解析可信 `AccessContext`，未授权直接 `401`），并可选暴露 `vfs:///` 只读 MCP Resources。

## 用可复现实验检验边界：测试验证了什么，还没验证什么

概念写得再顺，不拿反例和故障路径撞一遍都是纸上谈兵。我在本地 Node `v24.13.0` 环境下完整执行了 [AgentVFS v0.1.0](https://github.com/Zuckli/agentvfs) 的校验套件（`npm run verify`，包含清理、TypeScript 全量编译与 Vitest 测试）以及三个端到端示例：5 个测试文件、17 项用例全部通过，测试总耗时 `1.09s`，不依赖任何外部数据库或 Docker 守护进程。

下表按安全与并发不变量整理了这轮实测直接检验过的路径（对应仓库 `tests/*.test.ts` 与 `examples/*`）：

| 检查项 | 真实触发方式 | 实测结果 | 这条结果实际证明了什么 |
| --- | --- | --- | --- |
| 软链接文件与目录逃逸 | 在挂载目录放指向 `tmpRoot` 外机密文件的软链和目录软链，执行 `list` 与 `readText` | `list` 自动跳过；直读抛 `VFS_SYMLINK_FORBIDDEN`，错误消息不含 `tmpRoot` | 逐段 `lstat` + `O_NOFOLLOW` + 脱敏能拦住本地目录内的软链越界 |
| 沙箱硬链接偷渡 | 在 `workDir` 对宿主机外部文件创建硬链接后尝试 `commitView` | 被拦截，抛 `VFS_HARDLINK_FORBIDDEN` | `nlink === 1` 预检能阻止不可信脚本借硬链接把外部文件提交进正式库 |
| 多文件并发冲突原子性 | 沙箱外先改 `data/input.csv`，沙箱内同时提交 `['brand-new.txt', 'data/input.csv']` | 抛 `VFS_ETAG_CONFLICT`，随后查 `vfs.stat('brand-new.txt')` 为 `null` | 两阶段预检确保任一文件 CAS 冲突时整批零副作用中止 |
| 沙箱失败态双通道分流 | 子进程写 `.session/debug.log` 与 `bad-output.txt` 后以 `exitCode=1` 退出 | `.session/debug.log` 成功保留；提交 `bad-output.txt` 被 `VFS_PERMISSION_DENIED` 拒绝 | 报错现场可留存给下一轮 Agent，同时正式目录不被脏输出污染 |
| 租约期内权限实时撤销 | `prepareView` 携带跨 Scope `grant`，在 `commitView` 前撤销该 `grant` | `commitView` 被 `VFS_PERMISSION_DENIED` 阻断 | 租约本身不构成永久免死金牌，提交阶段仍受实时 `AccessContext` 约束 |
| 异常过期轮转 vs 干净复用 | `FileLeaseStore` 跨实例验证：干净 `releaseView` 后重开 vs 10ms 租约自然过期后重开 | 干净释放复用同一 `generation` 与目录 `ino`；过期后轮转新 `generation` UUID | 热容器 inode 复用与防迟到写入隔离两个目标在状态机上同时成立 |
| 多源异构统一检索 | 约 90 行 `VirtualCatalogProvider` 挂在 `sources/catalog`，与 `MemoryProvider` 共存 | `Glob("**/*.md")` 同时命中两源；`Grep` 返回跨源精确行号 | 命名空间与检索能力沉淀在内核，新增异构只读源无需改工具层 |

<details>
<summary>本地 4 条命令复现全部测试与 3 个端到端示例</summary>

需要 Node.js `>=22`：

```bash
git clone https://github.com/Zuckli/agentvfs.git
cd agentvfs
npm install
npm run verify
```

还可以直接运行三个端到端脚本查看真实输出：

```bash
npm run example:overlay   # 多目录融合 + Overlay 遮蔽 + 主子共享 .session/ + Promote
npm run example:sandbox   # 真实子进程沙箱：exit=1 留存 .session/ 日志 + exit=0 CAS 原子回写
npm run example:provider  # 自定义虚拟只读 Provider 跨源 Glob / Grep
```

</details>

更重要的是把**这组验证还没有证明什么**单独摊开说清楚：

- **没有验证真实云存储的故障与一致性模型**。当前测试跑在本地 POSIX 文件系统和内存后端上，S3/OSS 的网络超时、弱一致性列举、大对象分片重试与条件 `If-Match` 边界尚未经过真实云端压测。
- **没有验证多 Pod 分布式抢锁**。内置的 `FileLeaseStore` 面向单机重启恢复；多副本 Kubernetes 共享 PVC 下的并发 `prepareView` / `commitView` 竞争，取决于上层注入的 PostgreSQL 或 Redis `LeaseStore` 实现。
- **不能直接推导出「接入 VFS 就能提升 Agent 任务成功率」**。测试验证的是安全不变量、并发一致性和接口复用性，而不是业务指标；对只有一个目录的简单脚本，引入这些保护层反而增加开销。

## 适用边界、Roadmap 现状与三条可迁移原则

把一套基础设施做成开源项目后，最清醒的收获往往不是「它能干什么」，而是「什么时候别用它，以及它明确不干什么」。

**什么时候不需要 VFS。** 如果你的 Agent 是单人本地 CLI 工具，只操作当前一个 Git 仓库，也不存在多租户隔离、草稿/正式发布分层或不可信代码回写问题，直接用操作系统原生 `fs` 就够了。VFS 引入的 Mount Table、租约状态机和物化副本都是真成本，只有当多源耦合、租户隔离和沙箱安全真的开始反复让你打补丁时，把它们收口到一层内核才划算。

**AgentVFS v0.1.0 的已交付边界与路线图。** 对开源能力必须把「已经交付」和「规划中」分开讲：

- **V1 已交付且通过测试**：`@agentvfs/core` 内核与 `VfsProvider` SPI、`LocalDirProvider` / `ScopedLocalDirProvider` / `MemoryProvider`、`SandboxViewManager`（含 `MemoryLeaseStore` 与 `FileLeaseStore`）、8 个标准 LLM 工具 + 4 框架薄适配 + `stdio`/`Streamable HTTP` MCP Server，以及自定义异构 Provider 示范。
- **规划中的 Roadmap（尚未内置）**：`@agentvfs/provider-s3`（S3 / R2 / OSS）、`@agentvfs/provider-postgres`、`@agentvfs/provider-git`、`@agentvfs/provider-http`（Notion / Confluence / Drive 只读连接器），以及面向多 Pod K8s 集群的 PostgreSQL / Redis 分布式 `LeaseStore` 和 OpenTelemetry Trace 集成。
- **明确不做的事**：不自带 Docker / K8s 容器编排与 OS 内核沙箱；不做内核态 FUSE 挂载；不承诺跨异构存储系统的分布式事务原子性；也不在内核里耦合「交付物槽位、审批流」这类业务域模型。

即便你的技术栈不是 TypeScript，或者不打算直接引入 [AgentVFS](https://github.com/Zuckli/agentvfs)，这套实践里仍有三条可以直接带走的设计原则：

1. **把「逻辑路径」和「物理隔离与身份」彻底切开**。模型只能看相对逻辑路径和不透明 ID；租户分桶、主子会话共享键与跨作用域单文件授权必须全部留在宿主构造的上下文里，并在错误返回前剥离任何宿主机绝对路径。
2. **把「随手写草稿」和「正式发布 / 沙箱回写」拆成两道门**。共享资产默认只读，用显式 `Promote` + `etag` 乐观锁把发布动作变成可审计边界；强制要求新建传 `etag: null`、覆盖传准确 `etag`，比在提示词里写十遍「小心别覆盖」管用得多。
3. **沙箱永远用带租约的物化视图，回写永远拆成「排查草稿」和「正式产物」双通道**。拒绝把宿主多租户存储直接 bind-mount 进不可信容器；命令崩了要留下 `.session/` 现场让下一轮能修，但正式文件必须走全量软/硬链接与 ETag 预检，过不了就一字节不落盘。

如果你正在搭建自己的 Agent Harness、或者想先用一个本地配置文件把多个目录按只读/私有/隐藏草稿拼起来挂给 Claude Code 或 Cursor 试试，可以直接从 [github.com/Zuckli/agentvfs](https://github.com/Zuckli/agentvfs)[3] 拉下来跑一遍 `npm run verify` 和三个示例脚本，对照源码看哪一层契约正好能省掉你正在手写的那堆胶水代码。

<details>
<summary>参考资料</summary>

1. Rob Pike, Dave Presotto, Ken Thompson, Howard Trickey, Phil Winterbottom — [The Use of Name Spaces in Plan 9](https://9p.io/sys/doc/names.html)（按进程/会话构造专属命名空间的原始设计）
2. Linux Kernel Documentation — [Overlay Filesystem](https://docs.kernel.org/filesystems/overlayfs.html) 与 [Overview of the Linux Virtual File System](https://docs.kernel.org/filesystems/vfs.html)
3. AgentVFS 开源仓库 — [Zuckli/agentvfs](https://github.com/Zuckli/agentvfs)、[架构设计详解](https://github.com/Zuckli/agentvfs/blob/main/docs/architecture.md)、[沙箱视图投影协议 (`agentvfs-sandbox.v1`)](https://github.com/Zuckli/agentvfs/blob/main/docs/sandbox-protocol.md) 与 [自定义 `VfsProvider` 指南](https://github.com/Zuckli/agentvfs/blob/main/docs/custom-providers.md)

</details>
