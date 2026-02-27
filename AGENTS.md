# lingti-bot Codex Instructions

本文件用于让 Codex 在本仓库中按项目约定工作。

## 任务与上下文

- 每次会话开始先阅读 `TODO.md`
- 当被要求处理 TODO 时，优先完成最上方未勾选项
- TODO 项完成后，直接从 `TODO.md` 删除该行

## 核心架构约束

### 配置优先级（必须保持）

所有配置都必须遵循固定优先级：

1. CLI flags（最高）
2. 环境变量
3. 配置文件 `~/.lingti.yaml`（最低）

新增可配置参数时，不得跳过任一层。

### 文档放置规则

- 影响全局的文档：放仓库根目录（如 `CONFIGURATION.md`）
- 平台或功能专项文档：放 `docs/`

## PR 与提交规范

### 分支与目标

- 默认目标分支是 `master`（见 `.github/workflows/test.yml`）
- 建议使用语义化分支名（例如 `feature/xxx`、`fix/xxx`）

### Commit 规范

- 使用 Conventional Commits 风格，示例：
  - `feat: add xxx`
  - `fix: handle yyy`
  - `docs: update zzz`
  - `test: add coverage for aaa`

### 提交前校验

提交 PR 前至少执行：

```bash
go build ./...
go test -race -count=1 ./...
```

### 安全要求

- API key、token、secret 等敏感信息必须使用环境变量
- 禁止把凭据提交到版本控制
