# ci-workflows（模板发行库）

CI 平台 workflow 模板的**只读发行副本**，单一事实源在内部平台仓库（不公开）。

| 文件 | 版本 | 说明 |
| --- | --- | --- |
| `templates/build-precheck.yml` | v1.3.7 | 远程构建（`BUILD_HOST`）→ 对象存储 → 预检；制品走局域网，artifact 仅归档 |
| `templates/e2e.yml` | v1.3.2 | E2E 执行 → 截图上传（test-shots 桶） |

用法（各组复制，不跨仓库 `uses`）：

1. 取 tag `v1.3.7` 对应文件，复制到自己仓库的 `.github/workflows/`（文件名保持不变）。
2. 业务 workflow 里 `uses: ./.github/workflows/build-precheck.yml`，配 `with` / `secrets: inherit`。
3. 参数、桶/键规则、职责划线、运行前提见 `templates/build-precheck.yml` 头部与平台文档。

> 本仓库未把文件放在 `.github/workflows/`：发布用 PAT 无 `workflow` scope，GitHub 拒绝推送该路径。因此采用「发行副本 + 各组复制」模式，各组用**各自的令牌**推自己仓库；不做 `uses: sftgroup/ci-workflows/...@v1.3.7` 直引用。

## 注意事项

- **`BUILD_CMD` 禁止含单引号**：模板以 `heavy-build bash -lc '<BUILD_CMD>'` 单引号整体包裹命令，命令内出现 `'` 会破坏远端 quoting。
- **npm 工程必须设 `PKG_MANAGER=npm`**（v1.3.4 起）：模板的预检运行时依赖安装、`next start` 及 e2e 安装默认按 pnpm 执行；`package-lock.json` 工程不设会因缺 `pnpm-lock.yaml` 失败（与 `BUILD_CMD` 无关）。
- **concurrency 兼容性**：若 GitHub 报 `concurrency is not allowed in reusable workflow`，把 `build` job 的 `concurrency` 段整体挪到**调用方 job**（`jobs.<job>.concurrency`），组名仍用 `ci-build-<PROJ>`、`cancel-in-progress: false`，串行语义不变。

## v1.3.7 变更

- **新增输入 `HEAVY`（boolean，默认 `false`）与 `HEAVY_LABELS`（JSON 数组，默认 `["self-hosted","linux","x64","heavy"]`）**：`HEAVY=true` 时 `build` 与 `precheck` 的 `runs-on` 改用 `HEAVY_LABELS`，把重 job 与轻 job 隔离。
- 语义：软闸门 = 「携带 `heavy` 标签的 runner 实例数」；平台增减标签即可调整并发上限；轻 job 不填该参数、行为不变。
- 注意：runner 为**仓库级**绑定，同一「池」无法跨仓库共享，该参数只能实现每仓库限流。
- 版本标记改为 `CI_TEMPLATE_VERSION=v1.3.7`。

## v1.3.6 变更

- **修复 precheck 取制品走公网**：改为优先 `mc` 从 MinIO `build-cache` 局域网直取 `fe-<sha12>.tgz`（`timeout 300`），失败才回退 `actions/download-artifact`；`upload-artifact` 保留仅作归档。
- 背景：83.6MB 制品经 GitHub artifact 下载实测 49–56 KB/s，单次预检多耗 20–30 分钟并占满 runner。
- 版本标记改为 `CI_TEMPLATE_VERSION=v1.3.6`。

## v1.3.5 变更

- **新增输入 `BUILD_HOST`**：可把构建分流到第二构建机（填 `<user>@<host>`）；两台需具备相同工具链与 `heavy-build` 双槽。
- `BUILD_HOST` 由顶层 `env` 移入 build job 的 `env`（`${{ inputs.BUILD_HOST }}`）。
- 版本标记改为 `CI_TEMPLATE_VERSION=v1.3.5`。

## v1.3.4 变更

- **新增输入 `PKG_MANAGER`（`npm` | `pnpm`，默认 `pnpm`）**，`build-precheck` 与 `e2e` 同步支持：
  - `build-precheck` 的 next 预检：`npm` → `npm ci --omit=dev --no-audit --no-fund` + `npx next start`；`pnpm` → `pnpm install --prod --frozen-lockfile` + `pnpm exec next start`（原行为）。
  - `e2e` 的安装依赖：`npm` → `npm ci --no-audit --no-fund`；`pnpm` → `pnpm install --frozen-lockfile`（原行为）。
  - 校验：非法值在解析参数/安装步直接 `exit 2`。pnpm 工程不传该参数，行为与 v1.3.3 完全一致。
- 版本标记改为 `CI_TEMPLATE_VERSION=v1.3.4`；e2e 模板版本号为 v1.3.2。

## v1.3.3 修正

- **P0 制品包名不一致（所有项目首跑必踩）**：v1.3.2 拉回时落到目录、保留远端名 `fe-<PROJ>-<sha12>.tgz`，而下游校验/上传/解包按 `fe-<sha12>.tgz` 取 → `ls: cannot access ...: No such file or directory`（exit 2）。keel 首跑实际踩到，曾在仓库内临时 `mv` 归一。v1.3.3 起拉回直接落成 `build-cache/<PROJ>/fe-<sha12>.tgz`；构建机的 `/tmp` 仍用 `fe-<PROJ>-<sha12>.tgz`，避免多项目撞名。
- **升级提示**：仓库里若保留 v1.3.2 时代的临时 `mv build-cache/${PROJ}/fe-${PROJ}-${sha12}.tgz ...`，升级 v1.3.3 后必须删除，否则源文件已不存在、`set -e` 下会失败。
- 版本标记改为 `CI_TEMPLATE_VERSION=v1.3.3`（构建日志的 `cmd=` 自带）。

## v1.3.2 修正

- **P0 SIGPIPE**：`tar -tzf ... | head -5` 在 `set -euo pipefail` 下 rc=141，会让构建/拉回成功后的 MinIO 上传与 artifact 全不执行、precheck 解包前即挂。统一改 `tar -tzf ... | sed -n '1,5p'`（sed 读完整个流，不产生 SIGPIPE）。
- **P1 串行**：删除 `$RUNNER_TEMP` 下的 `flock`（job 级临时目录不跨 job、只作用单台 runner，跨 job/跨机零互斥）。改用 `build` job 级 `concurrency: {group: ci-build-<PROJ>, cancel-in-progress: false}`，由 GitHub 调度层互斥，跨 4 台 runner 均生效。
- **P2 版本标记**：远程构建注入 `CI_TEMPLATE_VERSION=v1.3.2`，构建日志的 `cmd=` 自带模板版本，便于按版本归因。

## v1.3.1 修正（历史）

- **mc 必须分参**：`mc --config-dir "$RUNNER_TEMP/mc" alias set ci "http://${MINIO_HOST}" "$AK" "$SK"`。URL 内嵌凭据（`http://AK:SK@host`）mc 不解析，12s 不返回且别名不写入；build/precheck/e2e 三处已全改。
- **制品包根 = 产物目录**：`tar -C "$(dirname art)" "$(basename art)"`，tgz 首层即 `.next/` 或 `dist/`，兼容内部 `stagingctl has_artifact`；precheck 解到 `$GITHUB_WORKSPACE/$BUILD_ROOT` 并按 basename 断言/起服。
- `/tmp` 包名加 PROJ（`/tmp/fe-<PROJ>-<sha12>.tgz`）；`ARTIFACT_DIR` 相对 BUILD_ROOT 且限 `.next`/`dist`。

版本对应见 `VERSION`。
