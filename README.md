<div align="center">

# VIGIL: Vision-Gaze Based Imitation Learning

### Vision-Gaze Based Imitation Learning and Uncertainty-Aware Control for Safe, Assistive Robotic Manipulation

<p>
  <a href="#"><img alt="Status" src="https://img.shields.io/badge/Status-Under%20Review-b31b1b"></a>
  <a href="https://reubenob.github.io/VIGIL-Vision-Gaze-Based-Imitation-Learning/"><img alt="Project Page" src="https://img.shields.io/badge/Project-Page-1f6feb"></a>
  <a href="https://github.com/ReubenOB/Lerobot_Parallel_Gripper"><img alt="Hardware" src="https://img.shields.io/badge/Hardware-Open%20Source-2ea043"></a>
</p>

<img src="docs/static/images/user.jpeg" alt="Operator wearing Project Aria glasses controlling the bimanual VIGIL platform by gaze alone" width="55%">

<em>Gaze-only bimanual manipulation: the operator wears Meta Project Aria glasses and controls a $300 bimanual SO-101 robot through eye movements alone — gaze selects objects, eye gestures control execution, and an attention monitor pauses on inattention.</em>

</div>

---

## Overview

Gaze is often the **last voluntary output preserved** in progressive motor neuron disease, yet no manipulation framework uses eye-tracking as the *sole* control modality. **VIGIL** is a gaze-only bimanual manipulation framework built on a **~$300 platform** (dual SO-101 arms + Meta Project Aria glasses) with real-time gaze inference at 30 Hz. It introduces a **Vision-Eye-Action (VEA)** paradigm that replaces language conditioning with gaze-derived visual masks.

### Key contributions

1. **Gaze-only bimanual manipulation on $300 hardware** — real-time, direct gaze conditioning via Meta Project Aria, with no foundation-model intermediary.
2. **Inverted gaze masking (hard cutout)** — blacks out all pixels *except* the fixation region, producing a position-invariant policy-conditioning signal with no architectural change.
3. **Layered safety & supervisory control** — a Random Network Distillation (RND) attention monitor on the egocentric stream (100% detection, 3.7% false alarm) plus an eye-gesture state machine (pause / resume / rewind) for hands- and voice-free control with error recovery.
4. **Open-source hardware + a Decoupled Evaluation Pipeline (DEP)** that isolates hardware, policy, and gaze-conditioning contributions across three execution levels.

Validated on a **bimanual coffee-making task** (eight coordinated subtasks, six objects, 180 gaze-conditioned trials): **94.4% pod** and **92.2% cup** success with **0.6% colour confusion**.

## Hardware platform

![Annotated bimanual SO-101 platform](docs/static/images/hardware_platform.png)

| Component | Detail |
|---|---|
| **Arms** | 2 × SO-101, 5 effective DoF each, 240 mm separation, STS3215 servos (~$100/arm) |
| **Cameras** | 3 × USB RGB (two wrist, one top-down) @ 640×480, 30 fps (~$20 each) |
| **Gripper** | Custom parallel-linkage: rigid PLA links, compliant TPU fingertips, grip tape ([see submodule](#custom-gripper)) |
| **Eye tracking** | Meta Project Aria — 1408×1408 RGB + dual IR eye cameras; `social_eyes_uncertainty_v1` gaze model @ 30 Hz |
| **Compute** | NVIDIA RTX 5090; full pipeline sustains 30 Hz on a single GPU |
| **Total cost** | **~$300** excluding glasses |

### What the policy sees

![Camera views during coffee preparation](docs/static/images/camera_views.png)

Three robot RGB streams (wrist L/R + top-down) plus the **gaze-augmented Aria image** — the hard cutout — fed to the policy as a fourth camera input. The egocentric RGB also routes to the RND safety layer for attention monitoring.

## Custom gripper

The stock SO-101 gripper could not reliably grasp objects, and a geared parallel design sheared teeth under load. VIGIL uses a **custom parallel-linkage gripper** (rigid PLA linkages, TPU fingertips for compliance, grip tape for friction; prismatic 0 → −35 mm travel).

> 📦 **Full CAD, STL/STEP files, BOM, and step-by-step build + assembly videos** live in the
> [**`Lerobot_Parallel_Gripper`**](Lerobot_Parallel_Gripper) submodule →
> [github.com/ReubenOB/Lerobot_Parallel_Gripper](https://github.com/ReubenOB/Lerobot_Parallel_Gripper)

To pull it when cloning:

```bash
git clone --recurse-submodules https://github.com/ReubenOB/VIGIL-Vision-Gaze-Based-Imitation-Learning.git
# or, if already cloned:
git submodule update --init --recursive
```

## Mounting frame

CAD for the fixed bimanual mounting plate (rigid arm separation) lives in [`Mounting_Frame/`](Mounting_Frame).

## Results

**Combined-stage policy success (30 trials/colour, 180 total):**

| Stage | Object colours | Success |
|---|---|---|
| Stage 1 — Pods | gold / green / red | **94.4%** |
| Stage 2 — Cups | blue / green / red | **92.2%** |

Colour confusion: **1/180 (0.6%)**. Remaining failures were mechanical (servo drift, pod flipping, overshoot) — not perception or gaze conditioning.

**Safety layer (RND attention monitor):** full egocentric RGB with a ResNet-18 backbone gives **97.2σ** separation between attentive and distracted states — **100% detection, 3.7% false alarm**; with a 10-frame sustained filter the effective false-alarm probability is ~10⁻¹⁴.

## System architecture

VIGIL is organised into four ROS 2 layers — **Perception** (Aria RGB + eye tracking), **Intent** (gaze projection, hard cutout, scene classification), **Safety** (RND monitor, eye gestures), and **Policy** (ACT inference) — coordinated by an orchestrator finite state machine (`IDLE → RUNNING → PAUSED → RESETTING → COMPLETE`).

- **Policy:** Action Chunking Transformer (ACT) in [LeRobot](https://github.com/huggingface/lerobot), 60-step chunks @ 30 Hz, ResNet-18 backbone, 12 servo channels.
- **Stack:** Docker + ROS 2 Jazzy + LeRobot v0.4.2 + Aria SDK.

## Authors

**Reuben O'Brien**¹, **Rudy De-Xin de Lange**¹, **Geng Gao**², **Minas Liarokapis**³, **Gerardo Aragon-Camarasa**⁴, and **Lucas Gerez**¹

1. ARARA Lab, James Watt School of Engineering, University of Glasgow, Glasgow, UK
2. Independent researcher, Auckland, New Zealand
3. National Technical University of Athens, Athens, Greece
4. CVAS Group, School of Computing Science, University of Glasgow, Glasgow, UK

📧 Corresponding author: Reuben O'Brien — `r.obrien@glasgow.ac.uk`

## Citation

```bibtex
@article{obrien2026vigil,
  title   = {VIGIL: Vision-Gaze Based Imitation Learning and Uncertainty-Aware
             Control for Safe, Assistive Robotic Manipulation},
  author  = {O'Brien, Reuben and de Lange, Rudy De-Xin and Gao, Geng and
             Liarokapis, Minas and Aragon-Camarasa, Gerardo and Gerez, Lucas},
  journal = {Under review},
  year    = {2026}
}
```

## Acknowledgments

The Aria Research Kit glasses were provided by Meta Platforms, Inc. (USA).
