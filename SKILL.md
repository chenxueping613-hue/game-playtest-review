---
name: game-playtest-review
description: Verify whether a player can finish a quest, level or gameplay loop. Use for 游戏实测、任务流程验收、卡关复现 or reviewing gameplay recordings and logs for end-to-end completion.
---

# Game playtest review

Answer in the user's language. Lead with the outcome for the requested route and the first missing or broken transition.

## Define the run

Identify the build, entry point, initial save state, player controls, required route and observable finish condition from the request and available project evidence. State material assumptions. If the goal is ambiguous, distinguish reaching the destination from receiving quest credit.

For each required transition, pair an action with a visible or logged change. For an escort, track the player, follower and quest independently. For a pickup, compare inventory before and after. For a restart, check that stale flags and rewards clear as designed.

## Collect evidence

Use existing authorized play controls or the project's normal gameplay harness when available. Start with a disposable test state. Preserve personal saves and project files. Keep review and fixes within the requested scope.

Record a run ID, input method and evidence locator such as a video time, log event or observed HUD change. Mark restarts, scene reloads and build changes. Keep separate attempts distinct. A proxy pawn, teleport or forced flag can isolate a condition but only supports claims about that diagnostic test.

If only artifacts are available, review them directly. Check that timestamps, build and run identity support continuity. A final screenshot can establish a displayed state. It cannot establish the route taken. Give the shortest missing check if runtime access or evidence runs out.

## Investigate a break

Capture the last good state, input, expected transition and actual result. Check focus and movement before attributing a stall to gameplay. Use the game's timing rules when available. Report elapsed observation time when the expected delay is unknown.

When practical, repeat from the same starting state and vary one factor such as approach angle. Record attempts and outcomes by route. Preserve the original failure when a workaround succeeds. Label suspected causes as hypotheses. Stop repeating when another run adds no evidence.

## Decide and report

- **Pass / 通过** requires evidence of the specified change. End-to-end success requires all mandatory transitions in one continuous qualifying run.
- **Fail / 失败** requires an observed violation under the required conditions. Scope it to the tested attempt or route. Include inconsistent outcomes.
- **Unverified / 未验证** covers missing evidence, inaccessible controls and steps blocked by earlier failures. Identify the blocker.

Report the build and test method, then list each checkpoint with result and evidence. For failures include minimal reproduction steps, impact, frequency if known and a targeted retest. If a route is optional, report overall completion separately from route defects.

See [护送任务示例](examples/escort.md) for a failed route and a successful alternative.
