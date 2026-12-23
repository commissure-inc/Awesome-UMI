# Potential List — UMI-Citing Hardware Candidates

This is a working list for catalog review — not published on the live site until verified and added via the normal submission process.

| Field | Value |
|-------|-------|
| Source paper | [Universal Manipulation Interface (Chi et al., RSS 2024)](https://arxiv.org/abs/2402.10329) |
| Citation index | [Semantic Scholar](https://www.semanticscholar.org/paper/arXiv:2402.10329) (~564 citing papers, queried 2026-06-18) |
| Catalog scope | UMI-style handheld and hand/wearable interfaces for tactile and manipulation motion data collection |
| Last updated | 2026-12-23 |

## Priority legend

| Priority | Meaning |
|----------|---------|
| **P1** | Direct UMI lineage or explicit UMI-style extension |
| **P2** | Wearable / exoskeleton / tactile demonstration interfaces |
| **P3** | Handheld gripper or multimodal collection devices |
| **P4** | Teleoperation platforms — useful reference, may be borderline for scope |

## P1 — UMI lineage / extensions

| Name | Year | arXiv | Notes |
|------|------|-------|-------|
| [BifrostUMI](https://baai-aether.github.io/BifrostUMI/) | 2026 | [2605.03452](https://arxiv.org/abs/2605.03452) | Robot-free demos → humanoid whole-body manipulation (Pico 4 waist and foot trackers plus two fisheye UMI-style grippers). The [HumanoidUMI](https://baai-aether.github.io/HumanoidUMI/) page and [2606.27239](https://arxiv.org/abs/2606.27239) are this paper, submitted again by accident; further updates stay on 2605.03452. BAAI |
| Mobile UMI | 2026 | [2605.20894](https://arxiv.org/abs/2605.20894) | Mobile base + wrist/body cameras; decoupled kinematics |
| WT-UMI | 2026 | [2606.13232](https://arxiv.org/abs/2606.13232) | Tactile-based whole-body manipulation |
| UMI-Underwater | 2026 | [2603.27012](https://arxiv.org/abs/2603.27012) | Underwater manipulation without underwater teleop |
| Humanoid Manipulation Interface | 2026 | [2602.06643](https://arxiv.org/abs/2602.06643) | Robot-free humanoid whole-body demonstrations |
| EgoGuide | 2026 | [2606.14665](https://arxiv.org/abs/2606.14665) | Synchronized wrist + head cameras for UMI-style collection |
| [FOMI](https://robbyant-research.github.io/FOMI/) | 2026 | [2610.19839](https://arxiv.org/abs/2610.19839) | Bimanual handheld UMI with scissor-linkage mechanical force feedback (no force sensors); also usable for teleop. HKUST / HKU / Robbyant |
| [TacThru-UMI](https://tacthru.yuyang.li/) | 2025 | [2512.09851](https://arxiv.org/abs/2512.09851) | See-through-skin (STS) sensor for simultaneous visual + tactile perception on a UMI gripper. PKU / BIGAI, RA-L |
| [N0-TacUMI](https://research.neoteai.com/n0-foundation/) | 2026 | [2608.29601](https://arxiv.org/abs/2608.29601) | Handheld parallel gripper: 160° fisheye wrist camera + two vision-based tactile sensors, low-drift IR 6-DoF tracking, magnetic aperture sensing. NeoteAI / Fudan; part of N0-Foundation |
| [HALOMI](https://halomi-humanoid.github.io/) | 2026 | [2606.18772](https://arxiv.org/abs/2606.18772) | UMI + egocentric sensing: head + hand tracking and active ego view for humanoid loco-manipulation (Unitree G1). SJTU HIROL Lab |
| [PanTact](https://pantact.github.io/) | 2026 | [2610.12558](https://arxiv.org/abs/2610.12558) | Bimanual UMI grippers + egocentric vision + wearable body contact patches for humanoid whole-body dexterity. Stanford / Amazon FAR / CMU |
| [EgoMI](https://egocentric-manipulation-interface.github.io/) | 2025 | [2511.00153](https://arxiv.org/abs/2511.00153) | Quest 3S headset with head camera plus controller-mounted wrist cameras and robot flange mounts; active vision + whole-body data for semi-humanoids. UC Berkeley / xdof.ai |
| [OpenJaws](https://open-jaws.github.io/) | 2026 | [2610.36598](https://arxiv.org/abs/2610.36598) | Open-hardware UMI: modular 3D-printed gripper, ISO 9409-1-50-4-M6 flange, and a global-shutter fisheye stereo camera for metric self-localization; the same gripper bolts on for deployment. Apache-2.0 claimed; code, hardware, and data are still marked coming soon. NVIDIA |
| [DexPort](https://amberxie88.github.io/dexport/) | 2026 | [2610.32969](https://arxiv.org/abs/2610.32969) | Handheld 20-DoF Wuji hand plus fisheye camera on a Quest 2 controller; the same hand–camera module is used for collection and deployment, and commanded joint targets are recorded. Explicit UMI / DexUMI lineage, separate from the catalogued SEED-UMI exoskeleton. Code and printable parts: [amazon-far/dexport](https://github.com/amazon-far/dexport). Amazon FAR / Stanford / UCSD |
| [Specialist](https://specialist-ai.github.io/) | 2026 | — | Open handheld UMI: finger-driven gripper with an Insta360 X3 (dual fisheye, IMU, and audio) and printed AprilTag anchors; offline reconstruction yields a metric 6-DoF trajectory and gripper opening, and a matched actuated gripper shares the fingers and camera pose so policies deploy without retargeting. No computer, cable, or external tracker while collecting ($320, 315 g). Paper marked coming soon. Code: [specialist-ai/specialist](https://github.com/specialist-ai/specialist). UC Berkeley |
| [Soft YUBI](https://lute-corp.github.io/soft-yubi-site/) | 2026 | [2611.03779](https://arxiv.org/abs/2611.03779) | Battery-powered YUBI handheld whose soft TPU fingers are about 1.5× longer, open to 90°, match the robot gripper, and deform under load as a visual force proxy. Quest 3S pose, wrist camera, optional neck-mounted top camera, and a portable power station (no base station). About 99.7 h, 51,000+ episodes, 53 objects. Hardware repo and dataset use the PolyForm Noncommercial license. Distinct from the catalogued YUBI. Lute, UMI Arena @ CoRL 2026 |
| [UMI-Live](https://umi-live.github.io/) | 2026 | [2610.39385](https://arxiv.org/abs/2610.39385) | Self-contained bimanual UMI: each gripper integrates a camera, LiDAR–inertial SLAM, onboard compute, and power, with no external tracker or scene calibration. Releases about 39.7 h / 3,255 episodes (orange placement, pouring, towel folding) as LeRobot. Yale / CMU / AfterQuery / UPenn / Harvard, UMI Arena @ CoRL 2026 |
| [Eucalyptus](https://rai-inst.com/resources/workshop/eucalyptus-a-high-fidelity-multimodal-umi/) | 2026 | — | Backlash-free UMI redesign for sustained collection: wide-FOV RGB, encoder-measured gripper width, two off-the-shelf 3-DoF fingertip force sensors, and an Xvisio DS80 for 6-DoF pose. The workshop paper reports more than 18,000 demonstrations across three tasks. Distinct from the catalogued Koala gripper. RAI Institute, UMI Arena @ CoRL 2026 |

## P2 — Wearable / exoskeleton / tactile interfaces

| Name | Year | arXiv | Notes |
|------|------|-------|-------|
| AetheRock | 2026 | [2606.09777](https://arxiv.org/abs/2606.09777) | Arm-worn teaching system; gripper force + vision + tactile |
| RoSHI | 2026 | [2604.07331](https://arxiv.org/abs/2604.07331) | Hybrid suit: sparse IMUs + Project Aria glasses |
| WHED | 2026 | [2602.17908](https://arxiv.org/abs/2602.17908) | Wearable hand exoskeleton for in-the-wild demo capture |
| MILE | 2025 | [2512.00324](https://arxiv.org/abs/2512.00324) | Mechanically isomorphic exoskeleton + fingertip visuotactile |
| HumanoidExo | 2025 | [2510.03022](https://arxiv.org/abs/2510.03022) | Wearable exoskeleton for whole-body humanoid data transfer |
| OSMO | 2025 | [2512.08920](https://arxiv.org/abs/2512.08920) | Open-source tactile glove (12× 3-axis fingertip sensors) |
| TacCap | 2025 | [2503.01789](https://arxiv.org/abs/2503.01789) | Wearable FBG-based tactile sensor for human→robot transfer |
| DOGlove | 2025 | [2502.07730](https://arxiv.org/abs/2502.07730) | Low-cost open-source haptic force-feedback glove |
| GEX | 2025 | [2506.04982](https://arxiv.org/abs/2506.04982) | GX11 tri-finger hand + EX12 exoskeleton glove teleop kit |
| ExoStart | 2025 | [2506.11775](https://arxiv.org/abs/2506.11775) | Sensorized exoskeleton demonstrations for dexterous hands |
| ACE | 2024 | [2408.11805](https://arxiv.org/abs/2408.11805) | Cross-platform visual-exoskeleton dexterous teleoperation |
| DEXOS | — | — | Hand exoskeleton for in-the-wild dexterous teaching ([Semantic Scholar](https://www.semanticscholar.org/search?q=DEXOS%20Hand%20Exoskeleton%20System%20Teaching%20Robot%20Dexterous); arXiv ID TBD) |
| [WUDI](https://qiandao-liu.github.io/wudi/) | 2026 | — | Shared sensorized exoskeleton (16 rotary sensors, about $120 sensing assembly) with swappable passive replicas of the WUJI Hand and the LEAP Hand, plus embodiment-specific linkages. iPhone ARKit wrist pose and a palm RealSense D405, so collection frames match deployment without inpainting. Cornell, Dex-CoRL Workshop @ CoRL 2026 |
| [SoTa](https://sota-skin.github.io/) | 2026 | [2610.02338](https://arxiv.org/abs/2610.02338) | Sensor platform, similar to OpenTac: a soft capacitive tactile skin with one 202-taxel layout shared by the human hand and the robot hand (under $10 in materials per skin). Fabrication is planned for open source. Stanford / Tsinghua / Cambridge, UMI Arena @ CoRL 2026 |
| [TriMI](https://trimi-hand.github.io/) | 2026 | — | Wearable four-finger, 13-DoF hand (about $800 BOM, excluding tracker and wrist camera) used for direct demonstration, joint-level haptic teleoperation, and execution on the same hardware. The UMI Arena device list spells it TRIMI. arXiv and code are marked coming soon. UCLA / UC Berkeley, UMI Arena @ CoRL 2026 |
| [DexViTac++](https://xitong-c.github.io/DexViTac/dexvitac-plus.html) | 2026 | — | Bimanual extension of the catalogued DexViTac: two 240 g hand units (21-DoF magnetic–inertial capture, wrist cameras, fingertip tactile) plus a 252 g egocentric head unit and three stereo–inertial streams. The page presents the rig and reconstruction; quantitative evaluation is left to future work. HUST / DexSwarm, UMI Arena @ CoRL 2026 |

## P3 — Handheld grippers / multimodal collection

| Name | Year | arXiv | Notes |
|------|------|-------|-------|
| Visuo-Tactile Data Collection System with Haptic Feedback | 2026 | [2605.08757](https://arxiv.org/abs/2605.08757) | Direct-drive gripper with operator haptic feedback |
| Low-Cost Tactile-Force-Controlled Gripper | 2026 | [2602.10013](https://arxiv.org/abs/2602.10013) | Force-regulated manipulation gripper |
| Low-Cost Vision-Based Tactile Gripper | 2026 | [2602.00514](https://arxiv.org/abs/2602.00514) | Vision-based tactile gripper for contact-rich tasks |
| FingerEye | 2026 | [2604.20689](https://arxiv.org/abs/2604.20689) | Continuous vision-tactile sensing for dexterous manipulation |
| FingerViP | 2026 | [2604.21331](https://arxiv.org/abs/2604.21331) | Fingertip visual perception for dexterous manipulation |
| ActiveGlasses | 2026 | [2604.08534](https://arxiv.org/abs/2604.08534) | Active vision from egocentric human demonstrations |
| Strawberry Robotic Operation Interface (SROI) | 2025 | [2501.16717](https://arxiv.org/abs/2501.16717) | Open-source device for dexterous manipulation demos |
| Sensorized gripper for human demonstrations | 2025 | [2503.14855](https://arxiv.org/abs/2503.14855) | Sensorized gripper hardware for human demo collection |
| MimicTouch | 2023 | [2310.16917](https://arxiv.org/abs/2310.16917) | Multi-modal human tactile demonstrations |
| X-Capture | 2025 | [2504.02318](https://arxiv.org/abs/2504.02318) | Open-source portable multi-sensory learning device |
| Touch-Linked Sleeve | 2025 | — | Haptic interface for augmented tactile teleop perception |
| Grasp EveryThing (GET) | 2025 | [2505.09771](https://arxiv.org/abs/2505.09771) | 1-DoF 3-fingered gripper with tactile sensing |
| [EgoHumanoid](https://opendrivelab.com/EgoHumanoid) | 2026 | [2602.10106](https://arxiv.org/abs/2602.10106) | Portable robot-free egocentric collection system for humanoid loco-manipulation; mainly a human + robot co-training framework, hardware details thin. OpenDriveLab |
| [ManipForce](https://sites.google.com/view/manipforce/) | 2025 | [2509.19047](https://arxiv.org/abs/2509.19047) | Purpose-built handheld gripper: rack-and-pinion trigger, dual RGB (RealSense D455/D405), wrist 6-axis F/T; wrist pose from an external Azure Kinect and ArUco markers. ICRA 2026; the learning contribution is FMT. Hardware materials listed as coming soon. GIST / KIMM |
| [OpenTac](https://opentac.github.io/) | 2026 | [2610.31661](https://arxiv.org/abs/2610.31661) | Sensor platform: open flex-PCB tactile skin (normal and shear) with CAD, sim, and USB readout. Generated layouts include UMI and YUBI finger pads among other robot surfaces. Johns Hopkins / MIT, CoRL 2026 |

## P4 — Teleoperation platforms (scope borderline)

| Name | Year | arXiv | Notes |
|------|------|-------|-------|
| SuperSuit | 2026 | [2603.06280](https://arxiv.org/abs/2603.06280) | Isomorphic bimodal interface for mobile manipulation |
| TRIP-Bag | 2026 | [2603.09226](https://arxiv.org/abs/2603.09226) | Portable plug-and-play teleop for arms and leaders |
| TriPilot-FF | 2026 | [2602.09888](https://arxiv.org/abs/2602.09888) | Whole-body teleoperation with force feedback |
| UniDex | 2026 | [2603.22264](https://arxiv.org/abs/2603.22264) | Foundation suite incl. human demo collection pipeline |
| Prometheus | 2025 | [2510.01023](https://arxiv.org/abs/2510.01023) | Open-source mocap teleop with force feedback (Vive Trackers) |
| U-ARM | 2025 | [2509.02437](https://arxiv.org/abs/2509.02437) | Ultra low-cost leader-follower teleop interface |
| Versatile Demonstration Interface (VDI) | 2024 | [2410.19141](https://arxiv.org/abs/2410.19141) | Flexible multi-modality demonstration collection |
| RoboMatch | 2025 | [2509.08522](https://arxiv.org/abs/2509.08522) | Mobile-manipulation teleoperation platform |
| Open-TeleVision | 2024 | [2407.01512](https://arxiv.org/abs/2407.01512) | Immersive active-visual-feedback teleoperation |
| Tool-as-Interface | 2025 | [2504.04612](https://arxiv.org/abs/2504.04612) | Human tool use as robot demonstration interface |
| Flying Hand | 2025 | [2504.10334](https://arxiv.org/abs/2504.10334) | Aerial manipulation teleoperation framework |

## Excluded from this list (cite UMI, but not primary hardware proposals)

These papers reference UMI but are primarily **algorithms, control stacks, or data adaptation** — not new collection hardware.

| Name | Year | arXiv | Reason |
|------|------|-------|--------|
| UMI on Legs | 2024 | [2407.10353](https://arxiv.org/abs/2407.10353) | Mobile whole-body control; reuses UMI gripper |
| UMI-on-Air | 2025 | [2510.02614](https://arxiv.org/abs/2510.02614) | Embodiment-aware policy guidance method |
| VISTA | 2026 | [2606.04708](https://arxiv.org/abs/2606.04708) | UMI data adaptation for VLA training |
| RDT2 | 2026 | [2602.03310](https://arxiv.org/abs/2602.03310) | Scaling study on UMI data; no new IF |
| UMI-Bench 1.0 | 2026 | [2606.10382](https://arxiv.org/abs/2606.10382) | Benchmark, not hardware |
| DM-UMI / BRIDGE | 2026 | [2606.26603](https://arxiv.org/abs/2606.26603) | Lab rig supporting a policy paper; no standalone device release |
| [MILD / AprilVINS](https://mild-web.github.io/) | 2026 | [2610.09857](https://arxiv.org/abs/2610.09857) | Millimeter-level end-effector localization method + dataset for UMI-style teaching; no new gripper |
| [Data Scaling Laws](https://data-scaling-laws.github.io/) | 2024 | [2410.18647](https://arxiv.org/abs/2410.18647) | ICLR 2025 oral; scaling study on 40k+ UMI demonstrations; no new IF |
| [GiT (Grounded in Time)](https://kk-stephen.github.io/grounded-in-time/) | 2026 | [2610.04255](https://arxiv.org/abs/2610.04255) | Temporal-grounding dataset and benchmark incl. UMI-style bimanual demos; benchmark, not hardware |
| [Data Pyramid](https://jasper-aaa.github.io/embodied-data-pyramid/) | 2026 | [2607.24744](https://arxiv.org/abs/2607.24744) | Survey with a UMI-data taxonomy and dataset table; useful source list, not hardware |
| [FLoRe](https://louis-leee.github.io/FLoRe/) | 2026 | [2610.35862](https://arxiv.org/abs/2610.35862) | Force-reactive policy and hybrid-compliance whole-body controller. Collection reuses two UMI-style grippers (wrist 6-axis F/T, RealSense D405, Vive Tracker 3.0) plus torso and ankle trackers; no standalone device release. Amazon FAR |
| [Pixel-UMI](https://pixel-robot.com/pixel-umi/) | 2026 | [2611.03647](https://arxiv.org/abs/2611.03647) | Method-centric pipeline that retargets head and gripper sensor demos to whole-body mobile manipulation (environment-aware retargeting, view masking, and DAgger). A wearable is co-designed with the Pixel robot; code is marked not yet released, and there is no standalone device release. CMU |

## Already in catalog (for reference)

UMI-citing hardware papers **already listed** in `umi_devices_data.json` include:

Fast-UMI, MV-UMI, UMI-3D, Cloud-UMI / UMIGen, LEGATO, ViTaMIn, ViTaMIn-B, Touch in the Wild, FlexiTac, TacUMI, exUMI, TAMEn, FreeTacMan, ForceMimic, DexCap, DexUMI, RealDexUMI, DEXOP, AirExo, AirExo-2, DexWild, YUBI, DEX-Mouse, Exo-ViHa, OmniUMI, ActiveUMI, HoMMI, ManiWAV, XRZero-G0, UMI-FT, RoboPocket, DexViTac, DexEXO, ART-Glove, Koala, Grabette, and related commercial kits (DAS, Pika Sense, etc.).

Added 2026-09-26: PolyUMI, SEED-UMI, iPhUMI, Aero UMI, TwinDEX, Omnibody Hand, FastUMI Pro, Orbbec UMI Finger / UMI Gripper, UME.

Added 2026-09-28: KIWI.

Added 2026-12-23: umi-101, MC-DexHand.

## Watchlist — not yet in the catalog (2026-09-26)

Public enough to revisit, but thinner or still overlapping an existing entry. Pika Pro is not listed: the Pika Sense entry already covers the Pika / Pika Pro suite.

| Name | Year | Source | Why it is still here |
|------|------|--------|----------------------|
| UMI ver.2 | 2026 | [Juejin post](https://juejin.cn/post/7659612380616245284) | 穹明智能 claims an open Vive Tracker 3.0 build. No project page or GitHub checked in yet |
| mimic U1 | 2026 | [X post](https://x.com/mimicrobotics/status/2077755038751924520) | Wearable matched to the mimic M1 hand. Announcement is the main public source |
| QUANXTA Zero G1 / E0 | 2026 | [Wikipedia](https://en.wikipedia.org/wiki/X_Square_Robot) | Family around XRZero-G0. Needs an official page before splitting or folding into that entry |
| GIFT | 2026 | [2609.14173](https://arxiv.org/abs/2609.14173) | Wearable flex + calibrated fingertip-FSR glove and a head camera. Single-author preprint, one evaluated task |
| DexFIT | 2026 | IROS 2026 paper 4021, Mon 15:38, Room 328 | "Kinematically isomorphic tactile glove." Title is on the program; abstract not public yet |
| HaptiLink | 2026 | IROS 2026 paper 1232, Mon 14:43, Room 304/305 | "One glove, two roles" shared tactile sensing. Abstract not public yet |
| Matrix Inno tactile gloves | 2026 | IROS 2026 exhibit | Three glove variants (pressure + pose). No stable product page yet |
| TachinGlove | — | — | Tactile glove; not clearly a manipulation-collection interface |
| AkaiEgo v1 | — | — | Wearable stereo. Egocentric vision, outside the handheld/wearable manipulation scope unless a manipulation interface is documented |
| HexaCercle glove | — | X | Tactile glove aimed at AGIBOT OmniHand. Official spec is thin |
| @acrosson modified UMI | — | personal build | Does not yet meet the paper / product / repository bar |
| Actuated UMI | 2024 | [Project page](https://actuated-umi.github.io/) | Borderline. Open motorized deployment gripper (3D-printed, Dynamixel) that replays demonstrations captured with a UMI gripper. It is the robot-side gripper, so it sits outside the collection-interface scope unless a collection mode is documented. TU Darmstadt |

## Commercial products — not yet in the catalog (2026-11-14)

Product pages checked on 2026-11-14. None of these names are in the README or `umi_devices_data.json`. Launch year is left blank where the page does not state one.

| Name | Year | Source | Why it is still here |
|------|------|--------|----------------------|
| SenseXperience | — | [Product page](https://io-ai.tech/en/sensexperience) | IO-AI family for egocentric and UMI-style capture (ego unit, wrist unit, gripper unit, and compute), with optional tactile sensing and EmbodiFlow post-processing to LeRobot, HDF5, or MCAP |
| FastUMI Go | — | [Product page](https://www.lumosbot.tech/products/fastumi-go) | Lumos backpack workstation (i9 PC, 23000 mAh pack, about 4.4 kg) that powers and stores data from FastUMI Pro or Ego Lite. FastUMI Pro is already catalogued; this row is the mobile compute rig, not a new gripper |
| XTac-UMI G1 | — | [Product page](https://www.xenserobotics.com/product/392226/detail/22) | Xense wearable two-finger visuo-tactile collector: two tricolor-light tactile sensors (120 fps, 0–25 N), 190° fisheye, pose under 3 mm, 9-axis IMU, and a backpack compute unit. About 370 g |
| MEgo Gripper | — | [Product page](https://www.maniformer.net/mego) | Maniformer (觅蜂) cable-free two-finger tactile gripper (millimeter pose, 2 MP at 60 fps, 1.6 mm tactile pitch) plus a separate MEgo View head and wrist camera rig. The two can run together |
| LivUMI | — | [Product page](https://livsynrobotics.com/products/umi) | LivSyn Robotics (灵生科技) bimanual handheld gripper: stereo and 195° fisheye cameras, 6-axis IMU, 0–100 mm opening at 20 N, optional 0.1 N tactile, 8 mm pose, and 1 ms hardware sync. Robot-free |

## Dataset candidates

Devices for these are already catalogued, listed above as candidates, or the dataset itself is not yet shown to be distinct.

| Name | Source | Notes |
|------|--------|-------|
| YUBI dataset (AIRoA) | [UMI Arena](https://umi-olympics.airoa.io/) | YUBI is catalogued. Arena materials describe a large handheld-data release; confirm the public split before adding a dataset row |
| FastUMI-10K | [FastUMI Pro product page](https://www.lumosbot.tech/products/fastumi-pro/) | Named as available through official channels. Not checked against the already-listed FastUMI-100K |
| ROCO IROS 2026 UMI Dataset | [Hugging Face](https://huggingface.co/datasets/rocochallenge2025/roco_iros2026_umi_dataset) | LeRobot episodes for an IROS challenge. Collection device is not a new interface |
| OpenNeoData | [Hugging Face](https://huggingface.co/datasets/NeoteAIEmbodied/OpenNeoData) / [N0-Foundation](https://research.neoteai.com/n0-foundation/) | 200k+ trajectories, 5,000+ hours across 6 embodiments incl. two handheld UMI device families (N0-TacUMI, P1 above); two gel visuotactile cameras on every gripper, 30 fps. Public subset of the 30k-hour NeoData corpus |
| Hy-Embodied-0.5-VLA-Data | [Hugging Face](https://huggingface.co/datasets/tencent/Hy-Embodied-0.5-VLA-Data) / [Tencent TAIROS](https://tairos.tencent.com/openSourceModels/hy-embodied-0.5-vla) | ~2,163 hours (22 tables × ~99.9 h), 70+ bimanual tasks, Lance format, ~18.8 TB. Collected with a custom fingertip UMI device + optical mocap that is not itself catalogued |
| Hoi! | [Project page](https://timengelbracht.github.io/Hoi-Dataset-Website/) / [2512.04884](https://arxiv.org/abs/2512.04884) | 3,048 sequences, 381 articulated objects, 38 environments, 4 embodiments incl. a handheld UMI gripper and a custom force + tactile Hoi! gripper (CAD released). ETH Zurich et al.; the Hoi! gripper may merit a device row |
| CosmoH2G | [Project page](https://cosmoh2g.github.io/) / [2609.07498](https://arxiv.org/abs/2609.07498) | 6,189 paired hand–UMI episodes across 1,254 objects, for a two-stage hand-to-gripper transfer method. Stock UMI gripper, so no new hardware. SIGGRAPH Asia 2026, CUHK-Shenzhen. The public release is still the raw processing result |
| Soft YUBI 100h | [Project page](https://lute-corp.github.io/soft-yubi-site/) / [Hugging Face](https://huggingface.co/datasets/LuteCorp/soft-yubi-100h) / [2611.03779](https://arxiv.org/abs/2611.03779) | 99.7 h, 51,000+ episodes, 53 objects, bimanual pick-and-place with the soft-finger YUBI in P1. PolyForm Noncommercial. The stock YUBI device is already catalogued |
| UMI-Live | [Project page](https://umi-live.github.io/) / [Hugging Face](https://huggingface.co/datasets/brandonyang/umi-live-dataset) / [2610.39385](https://arxiv.org/abs/2610.39385) | 3,255 bimanual episodes, about 39.7 h at 30 Hz, three tasks (orange placement, water pouring, towel folding), LeRobot. Device row is in P1 |

## How to promote an entry

1. Verify primary sources (paper, project page, GitHub).
2. Check scope against [ADD_DEVICE.md](https://github.com/commissure-inc/UMI-Data-Collection/blob/main/docs/ADD_DEVICE.md).
3. Submit via the live site *Contribute* tab or [Add a device issue](https://github.com/commissure-inc/Awesome-UMI/issues/new?template=add_device.yml).
4. Remove the row from this list once merged into `umi_devices_data.json`.
