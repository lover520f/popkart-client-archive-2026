# PopKart 客户端归档

一个用于 PopKart（国服跑跑卡丁车）全新客户端的归档工具。

## 状态

[![Client archiving](https://github.com/brownsugar/popkart-client-archive/actions/workflows/main.yml/badge.svg?branch=main)](https://github.com/brownsugar/popkart-client-archive/actions/workflows/main.yml)

## 本项目做什么

本项目会检查 PopKart 客户端是否出现新版本、下载变更文件、校验本地资产，并构建用于发布的压缩包。

归档包发布在 [Releases](https://github.com/brownsugar/popkart-client-archive/releases) 页面。

定时归档工作流的运行时间为：

- 工作日上午 10:00（CST）
- 工作日晚间 10:00（CST）

## 项目结构

```text
.
|- src/
|  |- check.ts
|  |- archive.ts
|  |- restore-cache.ts
|  |- core/
|  `- lib/
|- tests/
|- client/
|- archives/
|- meta.json
`- server.json
```

- `src/check.ts`：检查远程补丁信息，判断是否存在新版本。
- `src/archive.ts`：主流程入口；下载文件、校验文件、生成归档包并更新 `meta.json`。
- `src/restore-cache.ts`：把缓存的完整客户端 zip 还原到本地 `client/` 目录。
- `src/core/`：业务逻辑模块（差异计算、下载器、校验器、归档器、缓存构建）。
- `src/lib/`：各模块共用的辅助函数与工具。
- `tests/`：Vitest 测试套件与夹具。
- `client/`：校验与归档过程中使用的本地工作客户端文件。
- `archives/`：生成的、用于发布上传的 zip 产物。
- `meta.json`：最近一次归档版本的元数据（version/id/时间戳）。
- `server.json`：补丁查询默认的 socket 主机与端口。

## 前置要求

- Node.js 24.x
- pnpm 11.x
- 推荐 Windows 环境（CI 使用 `windows-latest`）

## 安装

```bash
pnpm i
```

## 命令参考

### 开发与质量

- `pnpm lint`：运行 ESLint 并自动修复。
- `pnpm lint:types`：运行 TypeScript 类型检查。
- `pnpm test`：运行 Vitest 测试套件。

### 归档命令

- `pnpm check`：从 socket 获取最新补丁信息；若配置了 `TCG_SERVER_ENDPOINT`，则直连失败时回退到它。
- `pnpm restore-cache`：把 `cache/` 中缓存的完整客户端 zip 解压到 `client/`。
- `pnpm archive --endpoint=... --id=... --version=... --mode=...`：运行完整归档流程。

## 环境变量

- `TCG_SERVER_ENDPOINT`（可选）
	- 当直连 socket 检查失败时，供 `pnpm check` 作为回退端点使用。

## 开发与发布流程

```mermaid
flowchart TD
  T{触发来源}
  T -->|本地| A[安装依赖]
  T -->|GitHub Actions main.yml| A

  A --> B[pnpm check]
  B --> C{发现新版本}

  C -->|否| N1[停止归档流程]

  C -->|是| D[还原缓存查找]
  D --> E[pnpm restore-cache]
  E --> F[pnpm archive --endpoint --id --version --mode]

  F --> G[构建 manifest 差异与删除文件清单]
  G --> H[按需下载补丁文件]
  H --> I[删除已移除文件]
  I --> J[校验本地文件]

  J --> K{全部文件有效}
  K -->|否，全部无效| L[下载完整客户端]
  K -->|否，部分无效| M[重下无效文件]
  L --> O[重新校验文件]
  M --> O
  O --> P{仍无效}
  P -->|是| Q[本次运行失败]
  P -->|否| R[继续]
  K -->|是| R

  R --> S[归档完整包与补丁包 zip 分卷]
  S --> U[从完整归档包重建缓存]
  U --> V[更新 meta.json]

  V --> W{执行上下文}
  W -->|本地| X[产物落在 archives 并更新本地 meta.json]
  W -->|GitHub Actions| Y[保存缓存、提交 meta.json、创建标签、发布 release]
```

### 场景

1. 无新版本
	- `pnpm check` 不输出 endpoint 即退出。
	- 归档流程提前停止。

2. 有新版本且缓存已预热
	- 先还原缓存的完整客户端 zip。
	- 归档步骤通常只下载变更的补丁文件。

3. 有新版本但缓存为冷
	- 没有可用的缓存完整归档包。
	- 流程继续；当校验需要时可能下载完整客户端。

4. 校验回退路径
	- 若全部文件无效，触发完整客户端下载。
	- 若仅部分文件无效，只重新下载这些文件。
	- 重试后文件仍无效，则本次运行失败。

5. 本地运行产物
	- 本地生成 `archives/*.zip`。
	- 本地更新 `meta.json`。

6. GitHub Actions 发布产物（`.github/workflows/main.yml`）
	- 保存完整客户端缓存供后续运行使用。
	- 将 `meta.json` 提交到 `main`。
	- 创建标签 `P<version>`。
	- 将 `archives/*.zip` 上传到 GitHub Releases。

7. Pull request 与分支检查（`.github/workflows/ci.yml`）
	- 仅运行质量检查：
	- `pnpm lint`
	- `pnpm test`

## 产物命名规则

### 说明

- 每个生成的 zip 都是独立包，可单独解压。
- 较大的归档包可能拆分为多个分卷（`SequenceNumber` 从 `01` 开始）。

### 完整包

```text
PopKart_Client_P{ClientVersion}_{SequenceNumber}.zip
```

### 补丁包

```text
PopKart_Patch_P{PreviousVersion}_P{ClientVersion}_{SequenceNumber}.zip
```

## 许可证

[GPLv3](LICENSE)
