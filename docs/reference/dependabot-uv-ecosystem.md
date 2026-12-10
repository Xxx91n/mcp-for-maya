# Dependabot: `pip` → `uv` 生态（让 `uv.lock` 自动同步）

- 日期：2026-12-10
- 状态：已落地
- 触点：`.github/dependabot.yml`、`.github/workflows/ci.yml`

## 问题

`.github/dependabot.yml` 的 Python 依赖更新用的是 `package-ecosystem: pip`，而
Dependabot 的 `pip` 生态**只改 `pyproject.toml`、从不重写 `uv.lock`**。本仓 `uv.lock`
是安装源（D-112），于是每个 pip bump PR 都把 `pyproject.toml` 升了而 `uv.lock` 仍是旧的，
必须人工补一次 `uv lock` 才能让 bump 真正生效。

## 根因（是遗留漏项，不是显式选型）

- `pip` 生态于 `d52074b9`（2026-09-19）加入，用途是"覆盖 dev-extra/stub 的版本 bump"，
  **比 `uv.lock` 引入（`26155e6d`，2026-09-27，D-112）早 8 天**。
- D-112 迁移动了 CI/pyproject/release/文档/ADR，但**同 commit 的文件集不含
  `.github/dependabot.yml`**；随后 `8eab6662` 只把 `uv.lock` re-lock 到 fastmcp 4.0.10，
  也没碰 dependabot 的 `package-ecosystem`。
- 退役决策台账（`git show '1c5befe^:docs/decision-ledger.md'`）里，关于 dependabot 的
  条目（D-033/D-036/D-089/D-100/D-105/D-112/D-119）只涉及 github-actions 生态、pre-commit
  生态、fastmcp 的 `ignore` 与注释——**没有任何条目选 `pip` 或 `uv`**。

## 为什么漂移是"静默"的

全仓 CI 用 `uv sync --frozen`（`ci.yml` 的 mypy/test、`coverage.yml`、`release.yml`）。
uv 官方语义：`--frozen` 直接按现有 `uv.lock` 安装，**不校验其是否与 `pyproject.toml` 一致**，
退出 0；只有 `--locked` / `uv lock --check` 才会在 stale 时报错。所以 pip 生态 PR 的
`pyproject.toml` 改动根本进不了环境，CI 却仍然绿。

## 决策

1. `.github/dependabot.yml`：`package-ecosystem: pip` → `uv`，保留 `monthly` 与
   fastmcp 的 `semver-major` `ignore`；加 `versioning-strategy: increase-if-necessary`
   （`>=` 范围仅在 bump 落到范围外时才移；exact `==` pin 照常 bump）。Dependabot 原生
   `uv` 生态（GA 2025-03-13）会跑 `uv lock`，把 `pyproject.toml` 与 `uv.lock` 放进同一个 PR。
2. `.github/workflows/ci.yml` 的 `lint` job 新增一步 `uv lock --check`，把
   `--frozen` 会静默放过的 `pyproject.toml ↔ uv.lock` 漂移在 CI 上变红（防人类改依赖忘补锁）。

## 调研依据（primary sources）

- uv: Using uv with Dependabot — `package-ecosystem: "uv"`，Dependabot 支持更新 `uv.lock`。
  https://docs.astral.sh/uv/guides/integration/dependabot/
- GitHub roadmap #1100 — Dependabot version updates 支持 uv，2025-03-13 GA。
- Dependabot 行为：新版本仍满足 `pyproject.toml` 约束时只更新 `uv.lock`（dependabot-core
  #12609、#12788）；`versioning-strategy` 在 uv 生态可用（#12162 已关闭）。
- uv: Locking and syncing — `--frozen` 不检查新鲜度，`uv lock --check` ≡ `--locked`。
  https://docs.astral.sh/uv/concepts/projects/sync/

## 已知短板与本仓适用性

- 传递依赖更新（#12428，已由 PR #13788 修）、安全更新（2026-01 修通）：本仓依赖面小，影响有限。
- uv workspace 成员不更新（#14103）：本仓为单包，**不适用**。
- `>=` 下界被 bump 的回归（#14908，私有库）：本仓依赖均在 PyPI，且已用
  `increase-if-necessary` 规避。

## 验证

```bash
uv lock --check                                   # 退出 0：锁与 pyproject 一致
uv run python .github/scripts/check_ci_wiring.py  # lint/mypy/test 工具与装配不变
uv run python .github/scripts/check_gate_registry.py
uv run python .github/scripts/check_doc_claims.py
```
