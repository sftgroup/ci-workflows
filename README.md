# ci-workflows（模板发行库）

CI 平台 workflow 模板的**只读发行副本**，单一事实源在 `.236` 的 `/home/steven/ci-platform/doc/ci-templates/`。

| 文件 | 版本 | 说明 |
| --- | --- | --- |
| `templates/build-precheck.yml` | v1.3.1 | 远程构建（.76 的 heavy-build 双槽）→ 制品 → 预检自检 → 存证 |
| `templates/e2e.yml` | v1.3.1 | E2E 执行 → 截图上传（test-shots 桶） |

用法（各组复制，不跨仓库 `uses`）：

1. 取 tag `v1.1` 对应文件，复制到自己仓库的 `.github/workflows/`（文件名保持不变）。
2. 业务 workflow 里 `uses: ./.github/workflows/build-precheck.yml`，配 `with` / `secrets: inherit`。
3. 参数、桶/键规则、职责划线、运行前提见 `templates/build-precheck.yml` 头部与平台文档。

> 本仓库未把文件放在 `.github/workflows/`：当前发布用 PAT 无 `workflow` scope，GitHub 拒绝推送该路径。因此采用「发行副本 + 各组复制」模式；如需 `uses: sftgroup/ci-workflows/.github/workflows/xxx.yml@v1.1` 直接引用，需换带 `workflow` scope 的令牌后重新发布。

## v1.3.1 关键修正

- **mc 必须分参**：`mc --config-dir "$RUNNER_TEMP/mc" alias set ci "http://${MINIO_HOST}" "$AK" "$SK"`。URL 内嵌凭据（`http://AK:SK@host`）mc 不解析，12s 不返回且别名不写入；build/precheck/e2e 三处已全改。
- **制品包根 = 产物目录**：`tar -C "$(dirname art)" "$(basename art)"`，tgz 首层即 `.next/` 或 `dist/`，兼容 `.41 stagingctl has_artifact`；precheck 解到 `$GITHUB_WORKSPACE/$BUILD_ROOT` 并按 basename 断言/起服。
- `/tmp` 包名加 PROJ（`/tmp/fe-<PROJ>-<sha12>.tgz`）；同 PROJ 多分支以 `flock` 串行（只锁槽不锁目录）；`ARTIFACT_DIR` 相对 BUILD_ROOT 且限 `.next`/`dist`。

版本对应见 `VERSION`。
