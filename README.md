# ai-workflow

方案 A 为 Linux 软件仓库装配 OpenSpec、Superpowers 和可选的 Lefthook。OpenSpec 记录变更范围和验收，Superpowers 提供实现和审查技能，Lefthook 在 Git 操作时执行项目配置的检查。

## 安装

准备 Git、Bash 和 [OpenSpec 2.1.1 的 Linux 可执行文件](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.1.1)。需要本地 Git 门禁时，也将 [Lefthook 的 Linux 可执行文件](https://github.com/evilmartians/lefthook/releases/tag/v2.2.2) 放入 `PATH`。可用 `openspec --version` 和 `lefthook version` 检查终端使用的版本。装配脚本从 GitHub 拉取固定版本的 Superpowers。整套装配可在没有 Node.js 的环境中运行。

将业务项目初始化为 Git 仓库后，运行以下命令。

```bash
/path/to/ai-workflow/bootstrap.sh /path/to/your-project
```

脚本用 OpenSpec 的 `core` 配置初始化 Codex 项目技能，并将 Superpowers `v6.1.1` 固定提交的技能和许可证复制到 `.agents/skills/`。脚本保留已有规则、规约、同名技能和门禁配置。请按输出提示合并。如已配置自定义 Git hooks 或 `core.hooksPath`，请在项目现有的门禁中接入所需检查。

## 配置项目检查

下面两个文件都可按需提供，由业务仓库负责定义实际命令。示例中的 `test-fast` 和 `test` 是目标项目已有的 Make 目标。

- `scripts/check-fast.sh` 在提交前运行，可用于编译受影响模块或执行短用例。Make 项目可以写 `make test-fast`。
- `scripts/check-full.sh` 在推送前运行，可用于构建和集成测试。Make 项目可以写 `make test`。CMake 项目可在同一个脚本中配置、构建，再执行 `ctest --test-dir build --output-on-failure`。

Lefthook 从仓库根目录用 Bash 执行脚本。脚本应把失败退出码传给钩子。不存在的脚本会提示跳过，提交时的受保护路径检查仍会运行。也可以直接运行 `bash scripts/check-fast.sh` 或 `bash scripts/check-full.sh`。

## 日常开发与验收

1. 主 Agent 用 `openspec-propose` 写明范围、验收步骤和显式不交付项，在 `specs/` 写清关键场景的输入或前置条件和预期可观察结果，经人工确认后进入 `openspec-apply-change`。需要委派时，由获准分派的实现 Agent 按任务修改代码，在 `tasks.md` 留下与场景对应的断言和实测结果。
2. 独立审查者记录实际评审的提交 SHA 或 diff 范围，并核对测试断言是否证明了对应的规约要求。报告问题时写清位置、触发条件和后果；证据不足的场景列为未验证。`openspec validate <change-id> --strict` 检查规约文件，不能代替行为验收。
3. 收尾时分别记录「已验收」「已合入」「已推送」，只标记实际发生的状态。验收并合入后归档 OpenSpec 变更。发版沿用项目约定，例如 Git tag、构建制品、系统软件包或现有 CI 流程。

Git hooks 需在每个克隆中安装。代码检查脚本读取当前工作区。团队要求的验证可在 CI 中对提交执行相同脚本。

### A → B：划清基线并复跑验收

假设 A（`add-format-option`）给一个命令行工具增加 `--format text`，B（`add-json-output`）依赖它的参数解析来支持 `--format json`。

1. **主 Agent 准备基线和验收条件。** A 通过已有的 `make test-format-options` 后，取得提交授权，再把 A 范围内的改动留作本地检查点 `A_SHA`。分派 B 时带上 `add-format-option` 和完整的 `A_SHA`，并在 B 的 `specs/` 写清三项验收条件：指定两行输入时 JSON 的 `count` 为整数 `2`；原有文本输出不变；不支持的 `--format yaml` 返回退出码 `2` 且标准输出为空。本地检查点不等于验收、合入或推送，也不是所有小任务的必经步骤；普通任务不必为此建分支、做检查点或开 worktree。
2. **实现 Agent 留下可复跑的证据。** B 复用 A 的文本输出回归测试。本例的现有测试没有覆盖 JSON 字段值和不支持的格式，因此 B 在业务仓库保留最小验收脚本和两行合成 fixture，在 `tasks.md` 记录每个场景的实际命令、断言和结果。临时诊断只留结论及边界，不把 `/tmp` 路径当作复跑入口。优先使用本地 mock 或合成数据；外部服务和凭据要求单列，不记录凭据值，也不把未跑项目标为通过。
3. **独立审查者接续。** 先读 B 的 `tasks.md` 顶部，找到 `A_SHA`。如果 B 已有经授权提交的候选版本 `B_SHA`，用 `git show --no-patch "$BASE_SHA"` 确认基线，再用 `git diff "$BASE_SHA" "$REVIEW_SHA" --` 查看 B 的差异（变量分别填入 `A_SHA`、`B_SHA` 的实际 SHA）。确认这段差异只包含待评审改动后，记录两个 SHA 作为实际评审范围，并在对应的 B 版本中从仓库根目录复跑记录里的命令；不要在混有无关改动的工作区复跑后把结果归给该提交。B 没有提交时，可审查范围可辨的工作区 diff，明确记录实际检查的文件与差异范围，包括相关未跟踪文件。

   例如，若发现 `tests/acceptance/format-json.sh` 的 JSON 检查只判断能否解析，就指出实际断言所在行、触发条件和后果：两行输入误报 `{"count":1}` 时脚本仍会通过。这是验收断言的缺口，不等于候选实现已经输出错误的值。

如果 A 暂不能提交，在 B 的交接里写明当前 HEAD，以及作为前置基线的暂存、未暂存和相关未跟踪改动，区分 A、B 与无关改动。混合工作区的 HEAD 不代表完整基线，不要为制作检查点绕过门禁。如果另一台机器取不到本地 SHA 或对应改动，先通过已授权的方式取得并确认基线；无法分离 A 与 B 时，先澄清范围再评审，不把混合 diff 记成 B 的独立评审结果。

### `tasks.md` 示例

例中的 SHA、验收入口和结果用于演示，使用时替换为项目实际记录。「接续状态」始终放在文件顶部；交接时只更新这段摘要。下方任务清单和历史证据按实际进展维护，不为交接重写，不把旧轮次的验证当成当前结论。

```markdown
## 接续状态

- 基准 SHA：`A_SHA`（前置变更：`add-format-option`）。
- 已验证事项：在 B 候选版本 `B_SHA` 上，文本格式回归、JSON 字段值和非法格式三项均通过，见下方证据。
- 未验证事项：实际外部数据源未验证（需要测试服务及凭据，本轮未运行）。
- 下一步及负责人：独立审查 Agent 评审 `A_SHA` 到 `B_SHA` 的差异，在 `B_SHA` 复跑下方两条命令并核对三项断言。

## 任务清单

- [x] 在已有格式选项上实现 `--format json`。
- [ ] 完成独立审查，交给人工验收。

## 历史验证证据

在 B 候选版本 `B_SHA` 的仓库根目录执行：

- 文本格式回归 → `make test-format-options` 断言 `--format text` 的标准输出与 A 的预期文本逐字节一致 → 通过，输出一致。
- JSON 字段值 → `bash tests/acceptance/format-json.sh tests/fixtures/sample.txt` 断言对两行合成输入，`--format json` 的退出码为 `0`，标准输出可解析为 JSON 且 `count` 为整数 `2` → 通过，实际退出码为 `0`，`count` 为整数 `2`。
- 非法格式 → 同一次脚本运行另行调用 `--format yaml`，断言 CLI 退出码为 `2` 且标准输出为空 → 通过，CLI 实际退出码为 `2`，标准输出为空。
- 未覆盖：实际外部数据源；需要测试服务及凭据，未运行。

## 收尾状态

- 已验收：否。
- 已合入：否。
- 已推送：否。
```

## 从旧模板迁移

已装配过的业务仓库若要采用新的交接规则，请评审后把相应条款合并到现有 `AGENTS.md`，并按需给活跃变更的 `tasks.md` 补上顶部摘要。装配脚本不会覆盖现有规则；这项文档更新不需要重装 Git hooks。

已装配过旧版本时，将现有 `AGENTS.md` 和 `lefthook.yml` 中的测试和发布条目替换为上面的项目命令，再按项目约定安装或更新 Git hooks。若业务项目此前仅为工作流引入 `knip.json`、`.changeset/` 或 Node.js 依赖，请检查是否还有其他用途，再由项目移除对应文件或依赖。
