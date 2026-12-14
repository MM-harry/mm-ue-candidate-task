Motion Marble Candidate Task for external runtime data communication in Unreal Engine. The project was created in 5.6, though you are welcome to use any version.

The project contains a football pitch, a ball, two teams of three players and 2 goals.

Your task is to create a compelling match that ends 2-1 or 1-2. You must design a data format (JSON, CSV, your choice) and a loader so that an external file drives the match at runtime.

You are permitted to use C++ lightly, but Blueprint-only is preferred. You are allowed to use engine plugins (such as JSON Blueprint Utilities) but no third party assets are allowed.

Please add MM-harry as a collaborator, clone the repo, then push changes frequently as we are assessing general workflows just as much as final results.

Generative AI is not permitted.

Part of the assessment is how you are able to read and understand an existing Blueprint project, so this documentation only provides basic context. It is recommended to spend some time becoming familiar with the project yourself before implementing anything.

BPFL_Grid         Grid helpers (cell to world, bounds, goals)
BP_Pitch          Pitch and grid display
BP_GridActor      Base class for anything that sits on a cell
BP_Player         A player that moves one cell per step
BP_Ball           The ball that rolls when kicked
BP_Goal           Detects goals
BP_MatchManager   Runs the match: clock, steps, ball, score, events
WBP_Scoreboard    Score, clock and status

-The pitch is 16 x 10 cells. Blue defends the left goal, Red defends the right.
-The match runs in steps (default 0.5s each). The manager broadcasts OnStep every step.
-Each step, a player may move once to an adjacent cell (diagonals count).
-Moving onto the ball kicks it in the direction of the move.
-Everything else (rolling, blocking, goals, resets, full time) is handled for you.

If you have any additional questions, please reach out.
