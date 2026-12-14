# Game Playtest Review

一个用于游戏任务验收的 Codex Skill。把「这个任务能通关吗？」拆成玩家能执行的动作和可以核对的结果。

例如，玩家走进营地时，村民可能还停在门外。这个 Skill 会分别核对玩家位置、村民位置和任务结算，并给出复现路线。[查看完整验收示例](examples/escort.md)

## 安装

下载并解压仓库，把含有 `SKILL.md` 和 `examples` 的目录命名为 `game-playtest-review`，放到游戏项目的 `.agents/skills/` 下。确认文件位置为 `.agents/skills/game-playtest-review/SKILL.md`。在该项目中新开 Codex 会话。

## 试用

有可运行的游戏和控制工具时，可以直接提出验收目标。

> $game-playtest-review 从新存档出发，救出村民，经西门步行回营地。确认村民进门且奖励到账。遇到卡点给出复现步骤，只做验收。

也可以附上录像或日志，限定证据来源。

> $game-playtest-review 只看这份录像。列出哪些步骤可以确认，第一次卡住在几分几秒，还要补录哪一段。

适用于 Unreal、Unity、Godot 等项目的任务流程审查。实际操控游戏依赖当前环境提供的运行入口和输入工具。仓库提供验收指令与示例，无需安装引擎插件。

## License

[MIT](LICENSE)
