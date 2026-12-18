# Pep's polite bow, and what comes after

What we are building on top of the upstream Microduck stack, what exists so far, and what is next.
This page is for anyone working in this repo. Personal setup (which machine trains, local
launchers, what is pushed) lives in `SPEC.local.md`, which git ignores. Last updated 2026-12-17.

## Goal

Agent Pep (a Pollen Microduck) performs a polite bow on request: from standing, lean the trunk
forward 50° (a little past an apology; settled on 2026-12-17 after trying 37.5°, 50° and 60°), head turning down towards the bottom of
the bow, **hold it** while the flag is on, and rise again. It is a trained policy (reinforcement
learning in simulation), given to the robot as a skill named `bow`.

## The pieces

| What | Where |
|---|---|
| Robot software (daemon, `pep` CLI, simulator twin) | this repo, `Bits-Technology/quack-your-customer`, fork of `pollen-robotics/microduck` |
| Training code | `Bits-Technology/pep-compliance-training`, fork of `pollen-robotics/microduck_rl`, branch `pep`. Checked out beside this repo, which is where `scripts/duck-sim` looks for it |

Training needs an NVIDIA GPU. The twin (`pep wake`) does not.

## The training task

Task id `Mjlab-PoliteBow-Flat-MicroDuck`, in the training fork:

- `src/mjlab_microduck/tasks/microduck_polite_bow_env_cfg.py` — the environment and rewards
- the bow section at the end of `src/mjlab_microduck/tasks/mdp.py` — reward functions
- `tests/test_polite_bow_cfg.py`, `tests/test_body_view.py`

The command is a two-state flag (0 = stand, 1 = bow) in the first twist slot, built on the
sit-stand task's flag-and-slew.

Train, with a video clip every 100 iterations (`MUJOCO_GL=egl` is what lets the recorder get an
OpenGL context on a headless run):

```sh
MUJOCO_GL=egl uv run train Mjlab-PoliteBow-Flat-MicroDuck \
    --env.scene.num-envs 4096 --agent.max-iterations 1500 \
    --agent.logger tensorboard --agent.run-name bow-vN \
    --video True --video-length 200 --video-interval 100
```

Watch a checkpoint (viser, in the browser at `http://localhost:8080`):

```sh
uv run play Mjlab-PoliteBow-Flat-MicroDuck --checkpoint-file <model_N.pt> --num-envs 4 --viewer viser
```

Runs land in `logs/rsl_rl/polite_bow/<timestamp>_<run-name>/`. The tests need
`uv run --with pytest pytest tests/...`; pytest is not in the venv.

Headless check of a checkpoint (pitch, height, neck and head, beak height, centre of mass,
foot tilt, head contact): `uv run python scripts/bow_eval.py <model_N.pt> [none|play|train]`.
The task's default depth is 50°. `PEP_BOW_PITCH_DEG=37.5` in the environment trains another depth
without editing the task; set the same variable for `bow_eval.py` on such a run.

### Runs so far (1500 iterations each; v1 to v3 on the 14-joint robot, v4 on the 15-joint one)

| Run | Result |
|---|---|
| bow-v1 | L1 pitch term had the wrong sign |
| bow-v2 | Sign fixed. Learned a *kneeling* bow: 38° tilt but trunk at 36 mm, because standing height was only an additive reward |
| bow-v3 | Bow rewards gated on standing height (training fork commit `0b508dea`). A standing bow: 37.5°, trunk 113–115 mm, no falls under shoves. Flaw: the head goes down by one full neck swing (−1.58 rad) instead of the neck/head split the reward asks for |

| bow-v4 | 2026-12-17, first run on the 15-joint robot. Fixes what watching v3 on the twin showed: it leaned back on its heels and rested its head on the floor. New terms: whole-body centre of mass held over the feet, soles flat, beak tip kept 3 cm clear, a head touch costs and ends the episode, and the head-pose reward no longer averages a swung neck away. Result in `bow_eval.py`: 37.4° held, trunk 113 mm, beak 116 mm above the floor, centre of mass within 1 mm of its standing spot, feet within 1° of flat, no head contact, neck 0.26 and head 0.96 rad (targets 0.15 and 0.95). Under training-strength shoves: 37.1°, beak never below 102 mm, no head contact, no falls |
| bow-v4-50deg | **The bow of record.** The v4 recipe at 50°. Stands: 48.8° held at 114 mm, beak 100 mm clear, centre of mass 2 mm forward, feet within 1.4° of flat, no head contact; under shoves 49.3°, beak never below 92 mm, no falls |
| bow-v4-60deg | The v4 recipe at 60°. **Did not learn the bow**: it starts down, reaches 20–28°, then settles at about 17° and holds that, upright and stable. Not known whether 60° is out of reach with the weight over the feet at standing height, or whether training simply settled for a compromise |

Upstream gave the robot a 15th actuated joint (the mouth) in December 2026: 65 observations
and 15 actions, where v1 to v3 had 61 and 14. Old checkpoints still load for `play` and
`bow_eval.py`, because upstream's loader extends them to the new layout, and an old exported
ONNX still runs on the twin, where the daemon keeps the mouth at home.

On the merged twin (2026-12-17), `pep do bow` with the 50° export: 52.4° on the twin's own pitch
reading (it reads about 2.2° standing), held 3 s with the trunk at 113 mm, upright again by 4 s.
The 37.5° v4 export read 40°, and the v3 export 35.8°.

## Skating (started 2026-12-17)

The next trick: Pep on a skateboard. The board is not built yet; it will probably be 3D printed.
Training has started on a placeholder so that the simulation can inform the print.

- **The board:** `src/mjlab_microduck/robot/skateboard.py` in the training fork. A 200 × 80 mm
  deck, 80 g, on four free-spinning wheels with fixed axles (it rolls straight; no steering),
  deck top 31 mm above the floor. The model is generated from the numbers in that file.
- **The stance:** sideways, as a skater stands, so the board rolls along Pep's left-right axis.
  At the standing pose the soles are 54 mm long and 126 mm apart outside to outside.
- **Step 1, task `Mjlab-SkateStand-Flat-MicroDuck`** (`microduck_skate_stand_env_cfg.py`,
  `tests/test_skate_stand_cfg.py`): stay standing on a board that starts rolling at up to
  0.6 m/s (0.3 for skate-v1) and is shoved under the duck. It is the bow task with the flag held at zero, moved
  onto the deck, so the policy has the bow's 65 inputs and 15 outputs. The policy cannot sense
  the board. Touching the floor ends the episode. Deck grip, board weight, wheel drag and
  placement on the deck are randomised; the deck's size is fixed per run.
- **Check a checkpoint:** `uv run python scripts/skate_eval.py <model_N.pt> [none|play|train] [coast m/s]`
  for SkateStand, `uv run python scripts/skate_try_eval.py <task id> <model_N.pt>` for the mount
  and push tasks. Runs land in `logs/rsl_rl/skate_*/`.
- **The other tasks** (`microduck_skate_mount_env_cfg.py`, `microduck_skate_push_env_cfg.py`,
  `tests/test_skate_push_mount_cfg.py`): `Mjlab-SkateMount-Flat-MicroDuck` steps up onto the
  board from the floor, and `Mjlab-SkatePush-Scooter-MicroDuck` / `-Sideways-` get the board
  moving. In the push tasks the twist asks for a board speed of 0.1–0.5 m/s.

| Run | Result |
|---|---|
| skate-v1 | 1500 iterations, 2026-12-17. In training, about 78% of episodes last the full 10 s with shoves at full strength (board jolted by up to 0.4 m/s every 2–4 s); most failures are stepping off the board, few are tipping over. In `skate_eval.py`, 30 s each: no shoves, no falls, feet within 19 mm of their spot, trunk within 4° of upright; training-strength shoves, no falls; play-strength shoves (every 0.7–1.5 s), one fall |

### The board on the twin

The twin can have the board too. `DUCK_SIM_BOARD=1 pep wake` parks it beside Pep; the simulated
body (`sim/body_server.py` in the training fork) then takes a `board` op that the daemon never
sends, reached through `scripts/duck-sim board` here:

```sh
pep ctl policy add skate <path/to/skate.onnx> --hold 20 --unwind 1
pep do skate && sleep 1.5 && pep sim board mount 0.2   # board under the feet, rolling at 0.2 m/s
pep sim board push 0.3                                 # shove the board
pep sim board park                                     # take it away, Pep back on the floor
```

`mount` lifts a standing duck by the deck's height and slides the board in sideways, as the
training task places it; nothing can climb onto the board by itself. Checked 2026-12-17 with the
skate-v1 export: Pep rides at 0.2 m/s for the skill's 20 s, upright within 3°, through a shove
each way. The twin's wheels have no drag, so there the board keeps its speed; in training the
drag is randomised and usually stops it within a second, so skate-v1 has mostly seen a board
that is nearly still. When the skill ends on the board, the ordinary standing policy keeps Pep on
it but creeps along the deck.

### The night of 2026-12-17: six unattended runs

All at 4096 ducks, 14,500 iterations together, 7 h 45 min on the desktop.

| Run | What it tried | Result |
|---|---|---|
| skate-v2 | SkateStand for a real slow roll: starting speeds up to 0.6 m/s (was 0.3), wheel drag at most 1e-4 N·m (was 4e-4), 3000 iterations | **Works.** `skate_eval.py`, 30 s each: no falls with no shoves, training shoves or play shoves; trunk within 9° under play shoves; board up to 0.6 m/s |
| push-scooter-v1 | Push off facing down the board: left foot on the deck (leg folded by the deck's height), right foot on the floor; the twist's x is the speed. 3000 iterations | **Pushes, too fast.** 16 ducks × 20 s: asked 0.30 m/s on average, board did 0.28, within 0.1 m/s 93% of the time, no falls. But it paddles at about 5.4 strokes a second (measured on the twin), with the board's speed swinging between 0 and 0.37 m/s on each stroke |
| mount-v1 | Step up onto the board from the floor, 2500 iterations | **Half.** A foot on the deck 92% of the time, both feet 4%; both got on at some point in 21 of 32 episodes, then one stepped off again. The reward pays enough for one foot |
| push-sideways-v1 | Push off from the sideways stance (the twist's y), 3000 iterations | **Failed.** The board did 0.00 m/s. With both feet on the deck there is nothing to push against; dropped |
| skate-v2-deck-200x100 | SkateStand on a wider deck, 1500 iterations | No falls, except one under play shoves |
| skate-v2-deck-240x100 | SkateStand on a longer and wider deck, 1500 iterations | No falls |

The three deck sizes are too close to choose between on 30 s per shove setting. Another size
for one run: `PEP_DECK_LENGTH_MM`, `PEP_DECK_WIDTH_MM`, given to training and to its evaluation
alike.

### Pushing on the twin

`pep sim board scooter` is the hand for the push stance: it folds the standing duck's left leg
and puts the board, at rest, under that foot, pointing the way the duck faces. It has to follow
the skill's start at once; 1.5 s late and Pep has fallen over on the bare floor.

```sh
pep ctl policy add push <path/to/push-scooter.onnx> --hold 20 --unwind 1 \
    --command 0.3,0,0 --command-min 0,0,0 --command-max 0.5,0,0
pep do push --command 0.3,0,0 && pep sim board scooter
pep sim board park
```

Checked 2026-12-18 with the push-scooter-v1 export, without a window: asked 0.3 m/s the board
does 0.19–0.27, asked 0.5 it does 0.47–0.49, leaning 5–8°, no falls in the skill's 20 s, and
Pep stands on the floor again after `park`.

### Next

- push-scooter-v2: pay for gliding between strokes and penalise fast changes of the pushing
  leg's commands, for fewer and longer strokes.
- The mount reward, so that one foot on the deck is not enough.
- Still planned: a slope, and steering, which needs a board with tilting axles.

On a flat floor, standing on a board rolling at a steady speed is the same problem as standing
on a still one, so "riding" has no task of its own; skate-v2 covers it. Nothing about the board
has been checked against a real print.

## Putting a trained bow on the twin

Export with `scripts/export.py <task> --checkpoint-file …` in the training fork (writes
`output.onnx`, normaliser baked in), then:

```sh
pep ctl policy add bow <path/to/bow.onnx> --hold 3 --command 1,0,0 --unwind 1.5
pep do bow
```

`scripts/duck-sim` carries `policy add` skills across a `pep wake`. The durable home is the Hub:
`uv run publish --repo <org/name> --onnx … --kind perpetual --unwind-s 1.5` (needs
`hf auth login`).

These options were checked against the code after the December merge (`robotctl policy add`,
`mjlab_microduck/export.py`, `mjlab_microduck/publish/cli.py`); they have not been run end to end
on the 15-joint robot. Two things are new since bow-v3. Export and publish take `--mouth`, which
says who drives the beak: `robot` (the default, the daemon) or `policy`. The bow leaves it at
`robot`. And `policy add` takes `--entry-pose`, standing unless told otherwise, which is what the
bow wants.

## Relationship to upstream

- **This repo** tracks `pollen-robotics/microduck` `main` through the `upstream` remote. Last
  merged on 2026-12-17 at upstream `7454b917`.
- **The training fork** tracks `pollen-robotics/microduck_rl` `develop` (remote `origin` there;
  ours is `bits`). Last merged on 2026-12-17 at `5cb94acc`.
- The two move together: the daemon and the simulator body in the training fork must agree on the
  joint count.

**There is no daemon-side bow.** An earlier choreographed bow (the ground pick run partway and
back) was dropped at the December merge, because upstream reworked how moves start in exactly
that code. `robotd`, `robotd-params` and `deploy/robotd.toml` are kept identical to upstream so
that catching up stays cheap; the bow is a `policy add` skill and nothing else.

What this repo adds over upstream: the `pep` CLI, the Nix shell (`flake.nix`), changes to
`scripts/duck-sim` and `robotctl`, and the README.

## Next steps

1. The merged twin stands (checked 2026-12-17). Still to check: walking. `scripts/duck-sim drive`
   defaults to 0.3 m/s, a number measured on the old simulator. Also: right after `policy add`
   the robot re-homes, and on the twin it pitched to 80° and recovered; find out whether that
   is expected.
2. The bow of record is 50° (`bow-v4-50deg`), chosen 2026-12-17 after watching it beside 37.5°.
   Open points: at 37.5° the neck settled at 0.26 rad against a 0.15 target, not yet measured
   at 50°; the depth limit lies somewhere between 50° and 60°, if anyone wants a deeper bow.
3. Publish to the Hub.
