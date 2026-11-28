# Bug log: milestone 2 (balancing, visual and minor fixes)

Found during the balance sim and the windowed showcase runs. Each entry: what, where, cause, fix.

| # | Bug | Where | Cause | Fix |
|---|---|---|---|---|
| 1 | Script errors `on_hit_frame` / `companion_flies` on null mid-fight | `stand_combat.gd` `_land()`, `_advance()` | Landing a hit can end the attacker's own move (staggered by a reflect, fight over), clearing `_move` before the next line uses it | Keep the move in a local in `_land()`; stop if `_move` went null after `_check_hits()` and inside its loop |
| 2 | Player's own body fills the left of the frame as a wild stand bursts out | `clash_director.gd` `_burst()` | Over-the-shoulder camera 1.8 m behind and 0.9 m right of the player's 0.8 m capsule | Camera further out and to the side, and the player's body hidden while the clash plays (it sat between camera and wild stand) |
| 3 | A big XP win queues a "LEVEL N" banner for every level, covering the middle of the screen for many seconds | `level_hud.gd` | One banner per queued level, shown one after another | One banner for the lot: the new level, "+N skill points" and the combined bonus |
| 4 | Key clash warning out of view when rebinding near the top of the list | `settings_menu.gd` | Warning sat under the last binding, below the scroll | Moved under the "Key Bindings" heading |
| 5 | Tutorial prompt drawn over the held pufferfish | `tutorial_visuals.gd` | Placed just under the crosshair | Moved lower |
| 6 | Whole fight stuck when screenshots are taken mid-cutscene | test harness only | Grabbing frames (`frame_post_draw` + `get_image()`) during a clash or the boss intro stalls their timers | Not a game bug: showcases only take screenshots once the player has control |
| 7 | Quitting sometimes crashes on exit (access violation), about 1 run in 4, after the world was loaded | Godot 4.7.2 shutdown | Pre-existing: reproduced on the previous commit (2 of 9 runs); freeing the scene before quitting made it no better | **Not fixed.** Happens only after Quit, saves are already written; test runner reports it separately |
| — | Blocky white patches on the water round a stand | `water.gdshader` | Per-facet foam on the flat-shaded low-poly water | By design, left as is |
