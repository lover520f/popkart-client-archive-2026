# AGENTS.md

## 1. 目的

本仓库用于归档 PopKart（国服跑跑卡丁车）客户端版本。

主要运行时职责为：
- 发现最新补丁元数据，
- 与上一次归档版本计算文件差异，
- 下载/更新/删除本地客户端文件，
- 校验完整性，
- 生成完整包与补丁包 zip 归档，
- 为后续运行重建缓存产物，
- 更新 `meta.json` 作为最近归档版本标记。

请把本文件视为人类或 AI 贡献者的操作手册。

## 2. 技术栈

- 运行时：Node.js 24.x
- 包管理器：pnpm 11.8.0
- 语言：TypeScript（NodeNext 模块解析）
- 执行方式：脚本用 `ts-node`
- _lint_：ESLint，配置来自 `@brownsugar/eslint-config`
- 测试：Vitest
- 网络：
  - manifest 与 TCG 端点请求用原生 `fetch`，
  - release 元数据与文件下载用 `undici`（`request`、`stream`）。
- 文件操作：
  - `node:fs/promises`、`node:fs`、`node:path`，
  - `fs-extra` 做稳健的文件移动，
  - `zip-lib` 做 zip 解压与创建，
  - `utimes` 恢复 mtime，
  - `zlib` 流做 gzip 解压。
- CI 平台：GitHub Actions（Windows runner）

## 3. 高层架构

### 3.1 入口点

- `src/check.ts`
  - 从 socket 发现最新补丁信息，
  - 若配置了 `TCG_SERVER_ENDPOINT` 则回退到它，
  - 与 `meta.version` 比较，
  - 存在新版本时导出 GitHub Action 输出（`endpoint`、`id`、`version`、`mode`）。

- `src/restore-cache.ts`
  - 把 `cache/` 中缓存的完整客户端 zip 还原到 `client/`，
  - 解压后删除缓存目录。

- `src/archive.ts`
  - 完整归档流程，
  - 编排差异、下载、删除、校验、归档、缓存重建与元数据更新。
  - 当没有 `patchFiles`（无新增或变更可下载）时跳过归档步骤。
  - 当 `NODE_ENV === 'test'` 或 `VITEST === 'true'` 时跳过缓存重建与 meta 更新。

### 3.2 核心模块

- `src/core/cli.ts`
  - 对归档入口必需 CLI 参数做严格解析与校验。

- `src/core/patcher.ts`
  - 加载当前与上一版 manifest，
  - 计算 `newFiles`、`changedFiles`、`removedFiles`、`patchFiles`，
  - 解析依赖 mode 的 base URL 规则。

- `src/core/downloader.ts`
  - 带重试与并发地下载补丁文件，
  - kart mode：移动前先 ungzip，
  - 完整客户端回退：下载最新 release 的完整归档包并解压。

- `src/core/validator.ts`
  - 按哈希校验本地文件（kart mode 用 CRC，tcg mode 用 MD5），
  - 删除损坏文件，
  - 为有效的 kart 文件恢复 mtime。

- `src/core/archiver.ts`
  - 构建补丁/完整 zip 产物，
  - 按远程文件大小预算分卷（每个 zip 分卷 2 GB）。

- `src/core/cache.ts`
  - 从生成的完整客户端归档包重建 `cache/`，
  - 名称归一化为 `PopKart_Client_1.zip`、`PopKart_Client_2.zip` 等。

- `src/core/types.ts`
  - 定义共享接口：`ClientFilePair`、`PatchDiff`。
  - 从 `src/lib/kart-patch.ts` 重导出 `KartPatchServerInfo`。

### 3.3 共享库

- `src/lib/kart-patch.ts`：socket 协议与 TCG 端点解析。
- `src/lib/kart-manifest.ts`：manifest 文件加载/解析（`files.nfo2`、`NT.txf`）。
- `src/lib/kart-files.ts`：文件模型与哈希/CRC 实现。
- `src/lib/utils.ts`：URL 拼接、gzip 解压、重试、并发 map、CLI 参数解析、时间辅助。
- `src/lib/paths.ts`：所有运行时目录/文件的规范路径解析器。
- `src/lib/env.ts`：可选/必需环境变量守卫。
- `src/lib/buffer-manager.ts`：扩展 `buffer-reader`，提供读取二进制 socket 数据的辅助（布尔、short、长度前缀 UTF-16LE 字符串）；仅由 `kart-patch.ts` 使用。

## 4. 领域与业务逻辑规则

### 4.1 版本基线逻辑

- 上一归档版本基线来自 `meta.json`（`meta.version`、`meta.id`）。
- 若 `meta.version >= latestVersion`，`check` 提前退出。
- `archive` 将当前远程 manifest 与由 `meta` 推导的基线 manifest 比较。

### 4.2 manifest 来源规则

- Mode `kart`：
  - endpoint 基于版本，
  - manifest 为 `files.nfo2`，
  - 哈希校验用 CRC。
- Mode `tcg`：
  - endpoint 路径含 ID token，
  - 当前 manifest 用当前补丁 ID，
  - 上一版 manifest 用 `meta.id`，
  - manifest 为 `NT.txf`，
  - 哈希校验用 MD5。

### 4.3 差异与文件操作

- `patchFiles` = 新增文件 + 变更文件。
- `removedFiles` = 上一版 manifest 中存在但当前 manifest 中缺失的文件。
- `removedFiles` 在校验前从 `client/` 物理删除。
- 仅当 `patchFiles` 非空时才创建归档 zip；无差异的运行完全跳过。

### 4.4 校验与回退行为

- 文件缺失或哈希不匹配即标记为无效。
- 损坏文件被删除并可重新下载。
- 若全部文件无效，归档流程从最新 GitHub release 资产下载完整客户端。
- 若仅部分文件无效，只重下无效文件。
- 重试后仍有无效文件，则流程失败。

### 4.5 归档产物行为

- 补丁包命名：
  - `PopKart_Patch_P{previousVersion}_P{currentVersion}_{NN}.zip`
- 完整包命名：
  - `PopKart_Client_P{currentVersion}_{NN}.zip`
- 序号从 `01` 开始并补零。

### 4.6 用于工作流分支的 CI 输出

`src/archive.ts` 设置 GitHub Action 输出：
- 当无补丁下载且无删除文件时 `noClientCache = true`。
- 当完整客户端归档包不可用于缓存重建时 `noFullClientCache = true`。

## 5. 仓库布局与归属

- `src/` 实现
- `tests/` core 与 lib 模块的单元测试
- `client/` 本地工作客户端文件（大二进制、运行时产物区）
- `archives/` 生成的 release zip
- `cache/` 生成/还原的缓存归档区（临时）
- `meta.json` 权威归档版本指针
- `server.json` 默认补丁 socket 主机/端口

## 6. 本地开发工作流

## 6.1 前置要求

- Node.js 24.x
- pnpm 11.8.0
- 优先 Windows 环境（与 CI 一致）

## 6.2 安装

```bash
pnpm i
```

## 6.3 主要命令

```bash
pnpm check
pnpm restore-cache
pnpm archive --endpoint=<url> --id=<token> --version=<number> --mode=<kart|tcg>
pnpm lint
pnpm lint:types
pnpm test
```

## 6.4 典型本地运行

1. 运行 `pnpm check`。
2. 若存在新版本，可选运行 `pnpm restore-cache`。
3. 运行 `pnpm archive --endpoint=... --id=... --version=... --mode=...`。
4. 检查 `archives/` 产物与 `meta.json` 变更。

## 7. CI/CD 行为

### 7.1 `.github/workflows/ci.yml`

- 在 pull request 与推送到 `main` 时运行。
- 在 Windows + Node 24.x 上执行 lint 与测试。

### 7.2 `.github/workflows/main.yml`

- 由定时调度、手动 dispatch 触发（版本 tag 推送触发当前在文件中被注释停用）。
- 顺序：
  1. `pnpm check`
  2. 还原缓存（若无新版本则仅 lookup）
  3. 需要归档时 `pnpm restore-cache`
  4. `pnpm archive ...`
  5. 符合条件时保存重建的缓存
  6. 自动提交 `meta.json` 并创建标签 `P<version>`
  7. 用 `archives/*.zip` 发布 release

## 8. 测试期望

当前套件验证：
- 归档入口的 CLI 参数校验。
- manifest 差异行为，含删除文件与 mode 相关 endpoint 处理。
- 下载器行为（空操作 no-op、release 抓取错误、完整客户端抓取、tcg 补丁流程）。
- 校验器行为（缺失/损坏/有效文件、mtime 恢复）。
- 归档器命名与补丁/完整归档生成。
- 缓存重建命名与顺序。
- socket 超时行为。
- 工具函数（`resolveUrl`、`ungzip`、`withRetry` 等）。

修改 `src/core/*` 或 `src/lib/*` 的行为时，须在同一次变更中更新 `tests/core/*` 或 `tests/lib/*` 的测试。

## 9. Agent 开发规则

- 变更保持最小且聚焦。
- 除非任务明确要求，不要提交 `client/`、`archives/`、`cache/` 下的大二进制变更。
- 保留 mode 相关逻辑（`kart` 与 `tcg`）以及与 `meta.json` 的基线差异语义。
- 不要绕过校验回退逻辑。
- 保持归档命名与分卷序号向后兼容。
- 除非有带测试的、刻意的可靠性/性能变更，否则维持并发/重试行为。
- 行为变更优先更新/新增测试。
- 为入口/工作流引入可复用格式化或辅助逻辑时，放入 `src/lib/utils.ts` 并在 `tests/lib/utils.test.ts` 新增/更新测试。
- 至少运行：
  - `pnpm lint`
  - `pnpm lint:types`
  - `pnpm test`

## 10. 常见变更 playbook

### 10.1 新增流程步骤

1. 在 `src/archive.ts` 的正确顺序阶段加入逻辑。
2. 失败处理保持在既有 try/catch 语义下。
3. 在 `tests/core/archive.test.ts` 新增/更新入口测试。

### 10.2 修改 manifest 解析

1. 更新 `src/lib/kart-manifest.ts` 的解析器。
2. 确认 mode 相关假设仍成立。
3. 更新 `tests/lib/kart-manifest.test.ts` 的解析器测试。

### 10.3 修改差异行为

1. 更新 `src/core/patcher.ts`。
2. 保持 `removedFiles` 行为显式且有测试。
3. 更新 `tests/core/patcher.test.ts`。

### 10.4 修改文件哈希/校验

1. 更新 `src/lib/kart-files.ts` 和/或 `src/core/validator.ts`。
2. 确保损坏处理与重试期望保持确定性。
3. 更新 `tests/lib/kart-files.test.ts` 与 `tests/core/validator.test.ts`。

## 11. 已知注意事项与风险

- 运行时依赖外部端点与 release 资产；保持错误信息清晰、可操作。
- `client/` 与归档操作可能很大；新代码避免不必要的全目录操作。

## 12. 变更完成定义

一次变更在满足以下条件时算完成：
1. 在适用处对 `kart` 与 `tcg` 两条路径实现均正确，
2. 测试覆盖该行为变更，
3. `pnpm lint:types` 与 `pnpm test` 通过，
4. archive/check/cache 输出与工作流条件保持兼容。
