<div align="center">

# Fixate

### Gaze-Only Imitation Learning with Attention-Aware Supervisory Control for Assistive Bimanual Robotic Manipulation

**Reuben O'Brien**¹, **Rudy De-Xin de Lange**¹, **Geng Gao**², **Minas Liarokapis**³, **Gerardo Aragon-Camarasa**⁴, **Lucas Gerez**¹

¹ ARARA Lab, James Watt School of Engineering, University of Glasgow, Glasgow, UK<br>
² Independent researcher, Auckland, New Zealand<br>
³ National Technical University of Athens, Athens, Greece<br>
⁴ CVAS Group, School of Computing Science, University of Glasgow, Glasgow, UK

*Accepted for publication in IEEE Robotics and Automation Letters (RA-L), November 2026*

<p>
  <a href="#"><img alt="Status" src="https://img.shields.io/badge/IEEE%20RA--L-Accepted%20for%20publication-2ea043"></a>
  <a href="https://github.com/ReubenOB/Lerobot_Parallel_Gripper"><img alt="Hardware" src="https://img.shields.io/badge/Gripper%20CAD-Open%20Source-2ea043"></a>
  <a href="docs/static/videos/vigil_teaser.mp4"><img alt="Video" src="https://img.shields.io/badge/Video-MP4-1f6feb"></a>
</p>

<img src="docs/static/images/hero.jpg" alt="Operator wearing Project Aria glasses in front of the bimanual SO-101 coffee-making cell" width="60%"><br>

<em>Fixate is designed to enable gaze-only bimanual manipulation for users with severe motor impairment. The operator wears Project Aria glasses and controls a bimanual robot through eye movements alone.</em>

</div>

---

> **Renamed:** this project was previously called **VIGIL** (Vision-Gaze Based Imitation Learning). The paper, code and page now use the name **Fixate**.

## Video

<p align="center">
  <a href="docs/static/videos/vigil_teaser.mp4"><img src="docs/static/images/teaser_poster.jpg" alt="Fixate video: click to play" width="80%"></a><br>
  <em>Click the image to play the video (110 s).</em>
</p>

## Abstract

Gaze is often the last voluntary output preserved in progressive motor neuron diseases, yet no manipulation framework uses eye-tracking as the sole voluntary command modality. We present **Fixate**, a gaze-only bimanual manipulation framework validated with low-cost, open-source SO-101 arms and Meta Project Aria glasses. Gaze inference runs at 30 Hz, and control follows a **Vision-Eye-Action (VEA)** paradigm that conditions policies on a gaze-derived visual mask where vision-language-action models use language. The work makes two contributions. First, a low-cost gaze-only system usable for both imitation learning and robot control, using an inverted gaze mask that blacks out all but the fixation region, with open-source gripper and frame designs and a decoupled evaluation that isolates hardware, policy, and gaze conditioning. Second, a supervision layer for operators who cannot intervene physically: an RND monitor flags attention diversion (100% of deliberate look-aways, 3.7% false alarm) and pauses execution, and eye gestures give hands- and voice-free pause, resume, and rewind. On a bimanual coffee-making task of eight subtasks and six objects, 180 gaze-conditioned trials reach **94.4% pod** and **92.2% cup** success with **0.6% colour confusion**, and the remaining failures trace to hardware precision. Reducing the control requirement to gaze alone is a step toward assistive manipulation for people who retain eye movement but no other voluntary motor function.

## Contributions

1. **A gaze-only system for both imitation learning and robot control, on a low-cost platform.** Open-source parallel-linkage grippers and a fixed bimanual mounting frame make the US$300 SO-101 platform usable for demonstration collection and gaze-driven execution. Policies are conditioned on an inverted hard-cutout mask that removes every pixel outside the fixation radius (Vision-Eye-Action), using Meta Project Aria for real-time gaze with no foundation-model intermediary. A three-way evaluation (trajectory replay, per-object policies, per-stage policies) isolates the contribution of hardware, policy, and gaze conditioning.
2. **A supervision layer for an operator who cannot physically intervene.** A Random Network Distillation (RND) monitor on the egocentric image detects attention diversion and pauses the robot, and an eye-gesture vocabulary (directional gaze, eye closure) gives pause, resume, and rewind without limb, hand, or speech function.

## Hardware platform

<p align="center"><img src="docs/static/images/platform_cad.png" alt="CAD rendering of the bimanual SO-101 platform" width="70%"></p>

<em>CAD rendering of the bimanual SO-101 platform. Each 5-DoF arm is mounted on a fixed plate with fixed separation. Three USB cameras provide top-down and wrist-mounted views. The custom parallel-linkage grippers use rigid PLA linkages with composite TPU fingertips and grip tape for compliant grasping.</em>

| Component | Detail |
|---|---|
| **Arms** | 2 × SO-101 (~$100 per arm), six STS3215 servos each (19 kg·cm stall), 5 effective DoF, 240 mm separation |
| **Cameras** | 3 × USB RGB (two wrist, one top-down), 640×480 at 30 fps (~$20 each) |
| **Gripper** | Custom parallel-linkage: rigid PLA links, TPU fingertips, 3M TB641 grip tape, 35 mm travel ([CAD](#custom-gripper)) |
| **Eye tracking** | Meta Project Aria (Gen 1): 1408×1408 RGB + dual IR eye cameras; `social_eyes_uncertainty_v1` gaze model at 30 Hz |
| **Compute** | Single NVIDIA RTX 5090; Docker + ROS 2 Jazzy + LeRobot 0.4.2 + Aria SDK |
| **Platform cost** | **~$300** excluding glasses |

### What the policy sees

<p align="center"><img src="docs/static/images/camera_views.png" alt="Camera views during inference" width="100%"></p>

<em>Camera views during inference. Centre: top-down workspace camera. Left/right: wrist-mounted cameras on each arm. Middle and top right: the operator's egocentric Aria RGB view and the hard gaze cutout the policy receives as its fourth camera input.</em>

## Custom gripper

The stock SO-101 gripper could not reliably grasp objects, and a geared parallel design sheared teeth under load. Fixate uses a **custom parallel-linkage gripper**: rigid PLA linkages, TPU fingertips that deform around irregular shapes such as pods, and grip tape that secures smooth surfaces such as cups. It works as a prismatic joint with 35 mm of travel.

> 📦 STEP and STL files plus step-by-step assembly videos are in the
> [**`Lerobot_Parallel_Gripper`**](https://github.com/ReubenOB/Lerobot_Parallel_Gripper) repository, included here as a submodule.

```bash
git clone --recurse-submodules https://github.com/ReubenOB/Fixate-Gaze-Only-Imitation-Learning.git
# or, if already cloned:
git submodule update --init --recursive
```

## System architecture

![Fixate system architecture and task execution flow](docs/static/images/system_architecture.png)

Fixate has four functional layers that communicate over ROS 2 topics:

- **Perception** streams the three robot cameras, joint states, and the Aria egocentric and eye streams.
- **Intent** projects gaze onto the egocentric image, applies the hard cutout (50 px radius), and classifies the target object.
- **Policy** runs closed-loop Action Chunking Transformer (ACT) inference in [LeRobot](https://github.com/huggingface/lerobot): 60-step chunks at 30 Hz, ResNet-18 backbone, 12 servo channels.
- **Supervision** runs the RND attention monitor on the full egocentric RGB and the eye-gesture controls.

An orchestrator runs these layers as a finite state machine (`IDLE → RUNNING → PAUSED → RESETTING → COMPLETE`), with transitions triggered by gaze gestures, RND alerts, or episode completion.

### Eye gestures

| Gesture | Action |
|---|---|
| Look left for 1.5 s | Pause |
| Look right for 1.5 s | Start / resume |
| Close eyes for 2.0 s | Rewind the last 5–8 s at half speed, then return to gaze selection |

## Task: bimanual coffee making

<p align="center"><img src="docs/static/images/storyboard.png" alt="Eight-subtask coffee-making storyboard" width="100%"></p>

<em><b>Stage 1 (Pod):</b> the left arm opens the machine lid, the right arm picks the selected pod and places it inside, and the left arm closes the lid. <b>Stage 2 (Cup):</b> the right arm picks the selected cup, the left arm presses the brew button, the system waits for the cup to fill, and the right arm returns the filled cup. The operator selects each object by looking at it.</em>

## Results

**Tier 2 per-stage policies (30 trials per colour, 180 in total):**

| Stage | Colours | Success |
|---|---|---|
| Stage 1: pods | gold / red / green | **94.4%** |
| Stage 2: cups | blue / red / green | **92.2%** |

Colour confusion was **1/180 (0.6%)**. The remaining failures were mechanical (servo drift, pod flipping, overshoot), not perception or gaze conditioning.

**Why the hard cutout:** an offline encoder ablation shows the cutout puts 40% of the encoder's response inside the gaze region, against 13–14% for additive representations (blur, brightness, Gaussian attention). Its features also stay almost unchanged when the frame is shifted, scaled, rotated, or relit (≤0.3% change), which makes the conditioning signal independent of operator position and lighting.

![Gaze-modulated representations with encoder activations](docs/static/images/gaze_encoder.png)

**Attention monitor:** RND on full egocentric RGB with a ResNet-18 backbone separates attentive from distracted frames by **97.2σ**, detecting **100%** of deliberate look-aways at a **3.7%** false-alarm rate. A 10-frame (1.0 s) sustained filter then triggers the pause.

![RND uncertainty trace during live execution](docs/static/images/rnd_trace.png)

## Citation

```bibtex
@article{obrien2026fixate,
  title   = {Fixate: Gaze-Only Imitation Learning with Attention-Aware Supervisory
             Control for Assistive Bimanual Robotic Manipulation},
  author  = {O'Brien, Reuben and de Lange, Rudy De-Xin and Gao, Geng and
             Liarokapis, Minas and Aragon-Camarasa, Gerardo and Gerez, Lucas},
  journal = {IEEE Robotics and Automation Letters},
  year    = {2026}
}
```

## Contact

Reuben O'Brien, ARARA Lab, University of Glasgow: `r.obrien@glasgow.ac.uk`

## Acknowledgments

The Aria Research Kit glasses were provided by Meta Platforms, Inc. (United States of America).
