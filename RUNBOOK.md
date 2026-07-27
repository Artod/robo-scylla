# robo-scylla — recording & training day runbook

Execute top to bottom. Steps marked ⚠ are the ones where a mistake costs the day.

## 0. Scene lock (no commands — ~20 min)

- [ ] Curtains closed, room lamps on (same light for recording AND final shoot).
- [ ] Ship parked diagonally in frame (long axis ~45° across camera view), harbor zone taped: ±2–3 cm, ±15°.
- [ ] Reach test via teleop: jaws touch nearest AND farthest warrior slot.
- [ ] Preview check: all warriors visible at once (no occlusion), gripper approach visible, no legs/feet/body in frame, no window in frame.
- [ ] ⚠ Camera mount taped in outline. From this moment until the final video is shot: nobody touches the camera.
- [ ] Follower clamped, clamp positions taped, cables taped down near base and behind camera.
- [ ] Warriors: all black, no mixing.

## 1. Session setup (Mac, one terminal, keep it open all day)

```bash
cd ~/robots/robo-scylla && source .venv/bin/activate
```

Find ports (they can change between days/replugs):

```bash
ls /dev/tty.usbmodem*
```

If unsure which is which: unplug the follower USB, run again, the missing one is FPORT. Then set the day's variables (paste your actual values):

```bash
export FPORT=/dev/tty.usbmodemXXXX LPORT=/dev/tty.usbmodemYYYY
```

Camera index (can shift after reboot/replug — verify every session):

```bash
lerobot-find-cameras opencv
```

```bash
export CAM=0
```

HF identity (login once per machine):

```bash
hf auth login
```

```bash
export HF_USER=Artod
```

## 2. Warm-up teleop (~10 min)

```bash
caffeinate -di lerobot-teleoperate --robot.type=so101_follower --robot.port=$FPORT --robot.id=scylla_follower --teleop.type=so101_leader --teleop.port=$LPORT --teleop.id=scylla_leader --robot.cameras="{ scene: {type: opencv, index_or_path: $CAM, width: 640, height: 480, fps: 30}}" --display_data=true
```

- Verify framing against tape marks in the rerun window.
- Practice 3–5 grab-and-flicks until brisk and consistent. Stay inside the wrist-roll tape marks.
- Ctrl-C to exit → arm goes limp: park it low first.

## 3. Rehearsal dataset (3 episodes, scrap repo)

```bash
caffeinate -di lerobot-record --robot.type=so101_follower --robot.port=$FPORT --robot.id=scylla_follower --robot.cameras="{ scene: {type: opencv, index_or_path: $CAM, width: 640, height: 480, fps: 30}}" --teleop.type=so101_leader --teleop.port=$LPORT --teleop.id=scylla_leader --display_data=true --dataset.repo_id=$HF_USER/robo-scylla-rehearsal --dataset.num_episodes=3 --dataset.single_task="Grab the warrior from the ship deck and throw it overboard" --dataset.episode_time_s=15 --dataset.reset_time_s=120 --dataset.streaming_encoding=true --dataset.encoder_threads=2
```

Keys (keep the terminal window focused): RIGHT ARROW = end episode early (press as soon as arm is back in lurk pose) · LEFT ARROW = discard and re-record current episode · ESC = end session (then it encodes + pushes).

After: open the dataset page on huggingface.co (your profile → datasets → robo-scylla-rehearsal), check video plays and looks right.

## 4. Main dataset (55 episodes, ~60–90 min)

Choreography rules — every episode:
1. Start AND end in the same lurk pose.
2. Grab the warrior NEAREST the arm. Always. One consistent rule.
3. Grab by the helmet plume, brisk snatch, flick toward the drop zone, release.
4. Depletion rounds: 5 warriors → episode → 4 → episode → … → empty → restock in NEW slot arrangement.
5. Botched a take? LEFT ARROW immediately, redo. Only clean episodes stay.

Reset window (30 s, teleop stays live, nothing is recorded, hands in frame are fine):
- Drive arm back to lurk pose via leader (already there if episode ended right).
- Nudge ship to a random pose inside the taped zone.
- Thrown warriors stay on the floor until restock; on restock rounds, collect and re-arm the deck in a NEW slot arrangement.
- Done early? RIGHT ARROW skips the rest of the reset wait.
- Arm start pose: same lurk pose every episode, a few cm of sloppiness is fine. Never start from a random pose.

```bash
caffeinate -di lerobot-record --robot.type=so101_follower --robot.port=$FPORT --robot.id=scylla_follower --robot.cameras="{ scene: {type: opencv, index_or_path: $CAM, width: 640, height: 480, fps: 30}}" --teleop.type=so101_leader --teleop.port=$LPORT --teleop.id=scylla_leader --display_data=true --dataset.repo_id=$HF_USER/robo-scylla-grabs --dataset.num_episodes=55 --dataset.single_task="Grab the warrior from the ship deck and throw it overboard" --dataset.episode_time_s=15 --dataset.reset_time_s=120 --dataset.streaming_encoding=true --dataset.encoder_threads=2
```

Need a break / crashed mid-session? Resume (num_episodes then means ADDITIONAL episodes):

```bash
caffeinate -di lerobot-record --robot.type=so101_follower --robot.port=$FPORT --robot.id=scylla_follower --robot.cameras="{ scene: {type: opencv, index_or_path: $CAM, width: 640, height: 480, fps: 30}}" --teleop.type=so101_leader --teleop.port=$LPORT --teleop.id=scylla_leader --display_data=true --dataset.repo_id=$HF_USER/robo-scylla-grabs --dataset.num_episodes=10 --dataset.single_task="Grab the warrior from the ship deck and throw it overboard" --dataset.episode_time_s=15 --dataset.reset_time_s=120 --dataset.streaming_encoding=true --dataset.encoder_threads=2 --resume=true --dataset.root="$(ls -dt $HOME/.cache/huggingface/lerobot/$HF_USER/robo-scylla-grabs* | head -n 1)"
```

## 5. B-roll full-clears (3 long episodes — replay insurance + edit material)

```bash
caffeinate -di lerobot-record --robot.type=so101_follower --robot.port=$FPORT --robot.id=scylla_follower --robot.cameras="{ scene: {type: opencv, index_or_path: $CAM, width: 640, height: 480, fps: 30}}" --teleop.type=so101_leader --teleop.port=$LPORT --teleop.id=scylla_leader --display_data=true --dataset.repo_id=$HF_USER/robo-scylla-fullclears --dataset.num_episodes=3 --dataset.single_task="Clear all warriors from the ship deck" --dataset.episode_time_s=90 --dataset.reset_time_s=120 --dataset.streaming_encoding=true --dataset.encoder_threads=2
```

## 6. Training on RunPod (L40S, ~$1.5–2 CAD)

Deploy: L40S · On-Demand · Secure Cloud · PyTorch template · 40 GB container disk · no network volume · SSH+Jupyter on.

In the pod terminal, in order:

```bash
apt-get update && apt-get install -y ffmpeg
```

```bash
pip install lerobot
```

CUDA proof (10 s — a number must print):

```bash
python -c "import torch; print(torch.__version__, torch.cuda.get_device_name(0)); x=torch.randn(2048,2048,device='cuda'); print((x@x).mean().item())"
```

```bash
hf auth login
```

```bash
export HF_USER=Artod
```

⚠ The recorder appends a timestamp to the Hub dataset name (e.g. robo-scylla-grabs_20260727_154210). Find the exact name in your datasets list at huggingface.co/Artod and set it here:

```bash
export DSREPO=Artod/robo-scylla-grabs_FILL_TIMESTAMP_FROM_HF
```

⚠ Dry run first — 100 steps on YOUR dataset (~5 min). Note the wall-clock: real run ≈ 200× the post-download step time.

```bash
lerobot-train --dataset.repo_id=$DSREPO --policy.type=act --output_dir=/workspace/train/act_scylla_dry --job_name=act_scylla_dry --policy.device=cuda --wandb.enable=false --batch_size=8 --steps=100 --policy.push_to_hub=false
```

Success = dataset downloads, loss lines print, checkpoint written. Then the real run (expect 60–90 min):

```bash
lerobot-train --dataset.repo_id=$DSREPO --policy.type=act --output_dir=/workspace/train/act_scylla_v0 --job_name=act_scylla_v0 --policy.device=cuda --wandb.enable=false --batch_size=8 --steps=20000 --policy.repo_id=$HF_USER/robo-scylla-act-v0
```

Healthy = loss decreasing then flattening. After it finishes: confirm the model repo exists on your HF profile → ⚠ Terminate the pod (not Stop).

## 7. Rollout on Mac (scene must match recording: same camera, light, taped zone)

```bash
lerobot-rollout --strategy.type=base --policy.path=$HF_USER/robo-scylla-act-v0 --robot.type=so101_follower --robot.port=$FPORT --robot.id=scylla_follower --robot.cameras="{ scene: {type: opencv, index_or_path: $CAM, width: 640, height: 480, fps: 30}}" --task="Grab the warrior from the ship deck and throw it overboard" --duration=60 --device=mps
```

One pick ≈ 15 s; the 60 s run covers several picks. Re-run to clear the deck. Expect v0 to be imperfect: note WHERE it fails (which slot, which phase — approach / grasp / throw), that defines the 10–15 targeted extra demos for v1 (record with resume into robo-scylla-grabs, retrain).

## 8. If things break

| Symptom | Fix |
|---|---|
| Overload error on a motor | Unplug follower 12V, wait 5 s, replug. Stay inside wrist tape marks. |
| "No status packet" / "Incorrect status packet" | Restart the command; if frequent, reseat USB cables. |
| Camera shows wrong feed | Re-run lerobot-find-cameras, update CAM. |
| Port not found | Replug, re-run ls /dev/tty.usbmodem*, re-export FPORT/LPORT. |
| Arm goes limp | Normal after any exit/crash — torque off. Catch it, restart command. |
| Record keys don't respond | Click the terminal window to focus it. |

## Budget

Pod: ~$1.5–2 CAD (train v0 + margin). Everything else: $0. Kill the pod the moment training ends.
