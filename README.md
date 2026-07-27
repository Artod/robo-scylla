# robo-scylla

An SO-101 arm plays Scylla: a fully autonomous ACT policy picks Greek-warrior figurines off a 3D-printed ship and throws them overboard. Behavior-cloned from 55 teleoperated demonstrations, runs on-device on a MacBook.

## Demo

[![Robot arm clears the ship deck — autonomous run](https://vumbnail.com/1213392564.jpg)](https://vimeo.com/1213392564)

**[▶ Watch the demo (Vimeo, 32 s)](https://vimeo.com/1213392564)**

## Setup

Single fixed scene camera. The ship parks anywhere inside a taped zone — position and heading randomized during recording — and figurine positions vary across episodes.

## Numbers

- 55 episodes recorded in ~90 min (15,550 frames @ 30 fps, ~9 min of demonstration data)
- ACT, 52M params, trained 20k steps in 17 min on a rented L40S (loss 6.8 → 0.18, seed 1000)
- Inference: 30 Hz on MacBook M5 Pro via MPS, policy fetched from HF Hub
- Success: near-100% on unoccluded deck slots; the farthest slot hides behind other figurines from the camera's viewpoint and fails — a wrist camera is the planned fix, not more data
- Ship pose generalization: policy tolerates ship placement anywhere inside the taped zone (position + heading randomized during recording)

## Cost

| Item | Cost |
|---|---|
| Cloud GPU (RunPod L40S, on-demand, incl. dry runs) | < $2 CAD |
| Dataset + model hosting (HF Hub) | $0 |
| Training quota, inference | $0 (local MPS) |

Three days from unboxing the arm to an autonomous policy.

## Artifacts

- Dataset: [Artod/robo-scylla-grabs_20260727_143318](https://huggingface.co/datasets/Artod/robo-scylla-grabs_20260727_143318)
- Policy: [Artod/robo-scylla-act-v0](https://huggingface.co/Artod/robo-scylla-act-v0)

## Reproduce

Stack: [lerobot](https://github.com/huggingface/lerobot) 0.6, Python 3.12, uv. `uv sync` restores the exact environment. The complete pipeline — calibration, teleop, recording protocol, training on a cloud GPU, on-device rollout — is in [RUNBOOK.md](RUNBOOK.md).
