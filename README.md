# Awesome UMI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Deploy GitHub Pages](https://github.com/commissure-inc/Awesome-UMI/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/commissure-inc/Awesome-UMI/actions/workflows/deploy-pages.yml)

> A curated list of UMI-style tactile and motion data-collection devices for robot learning.

Universal Manipulation Interface (UMI) style devices let people record manipulation demonstrations without a robot in the loop — handheld grippers and hand or arm wearables — together with the datasets and standards that surround them. Every entry is compiled from public sources (papers, project pages, repositories, product pages) and can be filtered and compared on the [live catalog](https://commissure-inc.github.io/Awesome-UMI/).

<!-- BEGIN SUMMARY -->
**78** devices · **12** datasets
<!-- END SUMMARY -->

Entries are grouped by device form and ordered oldest first. Each line reads: name, one-line summary, then organization, first public year, and license.

## Contents

<!-- BEGIN TOC -->
- [Handheld grippers](#handheld-grippers)
- [Wearable hands and gloves](#wearable-hands-and-gloves)
- [Wearable arms and exoskeletons](#wearable-arms-and-exoskeletons)
- [Datasets](#datasets)
- [Standards and policy](#standards-and-policy)
- [Talks and articles](#talks-and-articles)
- [Web catalog](#web-catalog)
- [Repository layout](#repository-layout)
- [License](#license)
- [Maintainer](#maintainer)
<!-- END TOC -->

<!-- BEGIN LIST -->
## Handheld grippers

- [Dobb-E / RUM](https://dobb-e.com/) - Suction-cup reacher-grabber with a wrist-mounted iPhone that records RGB-D and 6-DoF pose for household demonstrations — NYU (Lerrel Pinto Lab) et al., 2023, MIT ([paper](https://arxiv.org/abs/2311.16098), [code](https://github.com/notmahi/dobb-e)).
- [Fast-UMI](https://fastumi.com/) - No SLAM calibration required; decoupled hardware design — Shanghai AI Lab et al., 2024, MIT ([paper](https://arxiv.org/abs/2409.19499), [code](https://github.com/zxzm-zak/FastUMI_Data)).
- [ForceMimic / ForceCapture](https://forcemimic.github.io/) - Force-Centric Imitation Learning with Force-Motion Capture System for Contact-Rich Manipulation — Shanghai Jiao Tong University, 2024, MIT ([paper](https://arxiv.org/abs/2410.07554), [code](https://github.com/ForceMimic)).
- [LEGATO](https://ut-hcrl.github.io/LEGATO) - Cross-embodiment morphology support; same tool mountable on robot side — UT Austin Human Centered Robotics Lab et al., 2024, MIT ([paper](https://arxiv.org/abs/2411.03682)).
- [ManiWAV](https://maniwav.github.io/) - UMI parallel-jaw gripper with embedded piezoelectric contact microphone ('ear-in-hand') for synchronous in-the-wild audio-visual demonstration collection — Stanford University et al., 2024, MIT ([paper](https://arxiv.org/abs/2406.19464)).
- [UMI](https://umi-gripper.github.io/) - Relative-trajectory action representation, inference-time latency matching — Stanford University et al., 2024, MIT ([paper](https://arxiv.org/abs/2402.10329), [code](https://github.com/real-stanford/universal_manipulation_interface)).
- [ActiveUMI](https://activeumi.github.io/) - Portable VR teleoperation kit with robot grippers on Meta Quest 3s controllers; records operator head motion for active egocentric perception during bimanual in-the-wild collection — Shanghai University et al., 2025 ([paper](https://arxiv.org/abs/2510.01607)).
- [CLAMP](https://emprise.cs.cornell.edu/clamp/) - Sensorized reacher-grabber under $200 that records active and passive thermal, normal force, contact vibration, and proprioception from in-the-wild grasps — Cornell University et al., 2025, open hardware ([paper](https://arxiv.org/abs/2505.21495), [code](https://github.com/empriselab/CLAMP)).
- [Cloud-UMI / UMIGen](https://arxiv.org/abs/2511.09302) - Records RGB and point cloud jointly; no Visual SLAM; visibility-aware optimization — Tsinghua University (Shenzhen International Graduate School), 2025, open hardware.
- [DAS Fingers](https://www.genrobot.ai/products/finger) - Bionic two-finger handheld collector; 220 mm max opening; millimeter-level trajectory; automatic voice annotation — GenRobot AI, 2025, proprietary.
- [DAS Gripper](https://www.genrobot.ai/products/das) - UMI-inspired handheld multimodal collector (vision, tactile, audio, IMU, magnetic encoder); MCAP output; cloud compression to ~2% of original size — GenRobot AI, 2025, proprietary.
- [DM-DataClaw](https://www.dmrobot.com/en/products/) - Handheld parallel-jaw data collection gripper with vision-based tactile sensors (110,000 sensing units, 120Hz); used alongside DM-DataDex to build the Daimon-Infinity omni-modal dataset — Daimon Robotics, 2025, proprietary.
- [EgoMI](https://egocentric-manipulation-interface.github.io/) - Quest 3S controllers carry real robot grippers on a flange mount, driven by the triggers, while a head-mounted camera records the operator's active viewpoint — UC Berkeley et al., 2025 ([paper](https://arxiv.org/abs/2511.00153)).
- [exUMI](https://silicx.github.io/exUMI) - Extensible Robot Teaching System with Action-aware Task-agnostic Tactile Representation — Shanghai Jiao Tong University, 2025, MIT ([paper](https://arxiv.org/abs/2509.14688)).
- [MV-UMI](https://mv-umi.github.io) - Third-person view reduces OOD gap; ~47% gain on scene-understanding tasks — NYU Abu Dhabi, 2025, open hardware ([paper](https://arxiv.org/abs/2509.18757)).
- [Pika Sense](https://global.agilex.ai/products/pika) - Commercial UMI-style handheld collector: human demonstrations without a robot on-site; pairs with Pika Station for mm-level pose; homologous Pika Gripper for deployment on PiPER and other arms — AgileX Robotics, 2025, proprietary.
- [TacThru-UMI](https://tacthru.yuyang.li/v1/) - UMI data collector whose fingers are TacThru see-through-skin sensors, giving simultaneous close-up vision and marker-based tactile signals at the fingertips — Peking University et al., 2025, MIT ([paper](https://arxiv.org/abs/2512.09851), [code](https://github.com/YuyangLee/TacThru)).
- [Touch in the Wild](https://binghao-huang.github.io/touch_in_the_wild/) - In/outdoor in-the-wild visuo-tactile sync; joint representation learning via mask reconstruction encoder — Columbia University, 2025, MIT ([paper](https://arxiv.org/abs/2507.15062), [code](https://github.com/YolandaXinyueZhu/touch_in_the_wild)).
- [ViTaMIn](https://chuanyune.github.io/ViTaMIn_page) - No teleop robot required; visuo-tactile integration — UC Berkeley et al., 2025, open hardware ([paper](https://arxiv.org/abs/2504.06156)).
- [ViTaMIn-B](https://chuanyune.github.io/ViTaMIn-B_page/) - Eliminates SLAM drift; bimanual 6DoF unified via Quest 3 — Tsinghua University et al., 2025, open hardware ([paper](https://arxiv.org/abs/2511.05858), [code](https://github.com/chuanyune/ViTaMIn-B_code)).
- [BifrostUMI](https://baai-aether.github.io/BifrostUMI/) - Two fisheye handheld grippers plus PICO waist and foot trackers record five whole-body keypoints, so humanoid loco-manipulation demos are collected without the robot — Beijing Academy of Artificial Intelligence, 2026 ([paper](https://arxiv.org/abs/2605.03452)).
- [DexPort](https://github.com/amazon-far/dexport) - The operator carries the real 20-DoF robot hand on a Quest 2 handle and triggers finger skills, so demos record commanded joint targets with no hand embodiment gap — Amazon FAR et al., 2026, Apache-2.0 ([paper](https://arxiv.org/abs/2610.32969)).
- [Eucalyptus](https://rai-inst.com/resources/workshop/eucalyptus-a-high-fidelity-multimodal-umi/) - Hardened UMI redesign for sustained collection: a machined six-bar linkage with no measurable backlash, encoder-measured width, a triaxial load cell under each finger, and a dedicated tracking camera — RAI Institute, 2026 ([paper](https://rai-inst.com/wp-content/uploads/2026/10/Eucalyptus_CoRL_WorkShop_Updated.pdf)).
- [FastUMI Pro](https://www.lumosbot.tech/products/fastumi-pro/) - Lumos production handheld collector, separate from the 2024 Fast-UMI rig: from 635 g, 200 Hz, with vision SLAM or VIVE tracking to 1 mm static accuracy — Lumos Robotics, 2026, proprietary.
- [FOMI](https://robbyant-research.github.io/FOMI/) - Scissor-shaped handheld gripper whose handles are rigid with the actuation links, so object forces reach the operator's hand directly, with no force sensor or feedback actuator — The Hong Kong University of Science and Technology et al., 2026 ([paper](https://arxiv.org/abs/2610.19839)).
- [HoMMI](https://hommi-robot.github.io/) - UMI grippers augmented with egocentric sensing for whole-body mobile manipulation; cross-embodiment hand-eye policy with embodiment-agnostic 3D visual representation — Stanford University et al., 2026 ([paper](https://arxiv.org/abs/2603.03243), [code](https://github.com/xxm19/hommi)).
- [iPhUMI](https://behavior-prompting.github.io/) - UMI gripper with the GoPro replaced by an iPhone 15 Pro, using on-device ARKit for real-time pose and supporting bimanual plus optional head-camera capture — Stanford University, 2026, MIT ([paper](https://arxiv.org/abs/2606.30457), [code](https://github.com/real-stanford/iPhUMI)).
- [KIWI](https://lingfeng.moe/KIWI/) - Passive chopstick grippers with wrist-mounted Insta360 X5 cameras: rear lenses register both hands in one metric map, and one demo reconstructs a 3D Gaussian scene — Autel US, 2026 ([paper](https://arxiv.org/abs/2609.22809)).
- [Koala](https://rai-inst.com/resources/blog/handheld-robotic-data-collection/) - Co-designed handheld and electrically actuated variants share linkages, finger geometry, and sensor suite — RAI Institute, 2026, proprietary.
- [Mantis UMI](https://www.almond.bot/mantis-umi) - Handheld pair sharing the exact gripper geometry of the vendor's Axol dual-arm robot for direct policy transfer — Almond AI, 2026, partially open source ([code](https://github.com/almond-bot/axol)).
- [N0-TacUMI](https://research.neoteai.com/n0-foundation/) - Handheld parallel gripper with two vision-based tactile sensors whose streams and conventions match five instrumented robot platforms; it contributes 57% of NeoData's trajectories — NeoteAI et al., 2026 ([paper](https://arxiv.org/abs/2608.29601), [code](https://github.com/neoteai/N0-Foundation)).
- [OmniUMI](https://baai-aether.github.io/OmniUMI/) - Handheld multimodal UMI capturing RGB, depth, trajectory, marker-based tactile images, internal grasping force, and external wrench with bilateral gripper feedback — Beijing Academy of Artificial Intelligence, 2026 ([paper](https://arxiv.org/abs/2604.10647)).
- [OpenJaws](https://open-jaws.github.io/) - Global-shutter fisheye stereo camera recovers metric trajectories from vision alone, and the same 3D-printed gripper bolts onto ISO 9409-1-50-4-M6 robot flanges for deployment — NVIDIA, 2026 ([paper](https://arxiv.org/abs/2610.36598)).
- [Orbbec UMI Finger / UMI Gripper](https://www.orbbec.com/robot-free-data-collection/) - Manufactured handheld UMI Finger and UMI Gripper with fisheye RGB, mono SLAM, IMU, and opening angle, hardware-synced to under 1 ms — Orbbec, 2026, proprietary.
- [PolyUMI](https://polyumi-vista.github.io) - Wireless handheld gripper that records synchronized wrist video, optical tactile images, contact audio, and proprioception, and moves the same sensing finger onto the robot — Northwestern University et al., 2026, MIT ([paper](https://arxiv.org/abs/2609.29760), [code](https://github.com/PolyUMI-VisTA/PolyUMI-system)).
- [RoboPocket](https://robo-pocket.github.io/) - Robot-Free Instant Policy Iteration via AR Visual Foresight on a consumer smartphone; remote GPU inference with <150ms latency enables closed-loop online finetuning without physical robot deployment — Shanghai Jiao Tong University et al., 2026, open hardware ([paper](https://arxiv.org/abs/2603.05504)).
- [Specialist](https://specialist-ai.github.io/) - Printed handheld gripper whose only electronics are an Insta360 X3: no computer, cable, or tracker while collecting, and printed AprilTags give metric 6-DoF trajectories offline — UC Berkeley, 2026, MIT ([code](https://github.com/specialist-ai/specialist)).
- [TacUMI](https://tac-umi.github.io/TacUMI/) - A Multi-Modal Universal Manipulation Interface for Contact-Rich Tasks — Technical University of Munich et al., 2026, open hardware ([paper](https://arxiv.org/abs/2601.14550), [code](https://github.com/martelzhang/TouchGuide)).
- [TAMEn](https://opendrivelab.com/TAMEn) - Tactile-Aware Manipulation Engine for Closed-Loop Data Collection in Contact-Rich Tasks — Fudan University et al., 2026, Apache-2.0 ([paper](https://arxiv.org/abs/2604.07335)).
- [TRumi](https://www.trossenrobotics.com/trumi) - Hardened commercial UMI: replaces 3D-printed gear trigger with zero-backlash cam drive on dual linear rails and constant-force springs (0.4 lb pull), embeds multicolor finger identifiers in the mounts instead of stickers, and widens FOV to 177° via GoPro Ultra Wide Lens Mod — Trossen Robotics, 2026, proprietary.
- [umi-101](https://github.com/walterjansma/umi-101) - Turns the stock SO-101 gripper and its USB wrist camera into a handheld collector with no added sensors or printed parts, and rejects takes the 5-DoF arm could not follow — Walter Jansma, 2026, Apache-2.0.
- [UMI-3D](https://umi-3d.github.io/) - Adds 3D spatial perception while preserving UMI low cost and portability — The University of Hong Kong et al., 2026, partially open source ([paper](https://arxiv.org/abs/2604.14089)).
- [UMI-FT](https://umi-ft.github.io/) - Adds per-finger 6-axis force/torque sensing to a handheld UMI-style parallel-jaw gripper by mounting a coin-sized capacitive CoinFT sensor on each finger, with an iPhone supplying RGB, ultrawide RGB, depth and ARKit pose — Stanford University, 2026, MIT ([paper](https://arxiv.org/abs/2601.09988), [code](https://github.com/real-stanford/UMI-FT)).
- [UMI-Live](https://umi-live.github.io/) - Self-contained bimanual UMI: each gripper carries a camera, a LiDAR with IMU, a Raspberry Pi 5, and a battery, so it needs no external tracker or scene calibration — Yale University et al., 2026 ([paper](https://arxiv.org/abs/2610.39385), [code](https://github.com/AfterQuery-Research/umi-live)).
- [XRZero-G0](https://x2robot.com/x2go) - Wearable VR rig (PICO 4 + heterogeneous H/G grippers + backpack compute) with closed-loop Collection–Inspection–Training–Evaluation pipeline — X Square Robot, 2026, proprietary ([paper](https://arxiv.org/abs/2604.13001)).
- [YUBI](https://yubi.airoa.io/) - Open-source bidigital (two-finger) dexterous stack: glove + DYNAMIXEL gripper + stationary/portable collection rigs — Toyota Motor Corporation (Frontier Research Center) et al., 2026, partially open source ([code](https://github.com/Toyota/yubi-hw)).

## Wearable hands and gloves

- [DexCap (Stanford)](https://dex-cap.github.io/) - Scalable and Portable Mocap Data Collection System for Dexterous Manipulation — Stanford University, 2024, MIT ([paper](https://arxiv.org/abs/2403.07788), [code](https://github.com/j96w/DexCap)).
- [DEXOP](https://dex-op.github.io/) - A Device for Robotic Transfer of Dexterous Human Manipulation — MIT Improbable AI Lab et al., 2025, open hardware ([paper](https://arxiv.org/abs/2509.04441)).
- [DexUMI](https://dex-umi.github.io/) - Using Human Hand as the Universal Manipulation Interface for Dexterous Manipulation — Stanford University et al., 2025, MIT ([paper](https://arxiv.org/abs/2505.21864), [code](https://github.com/real-stanford/DexUMI)).
- [DexWild](https://dexwild.github.io/) - Dexterous Human Interactions for In-the-Wild Robot Policies — CMU (Pathak Lab), 2025, open hardware ([paper](https://arxiv.org/abs/2505.07813), [code](https://github.com/dexwild/dexwild)).
- [DM-DataDex](https://www.dmrobot.com/en/products/) - Five-finger glove-type dexterous data collection device with vision-based tactile sensors (110,000 sensing units, 120Hz); used alongside DM-DataClaw to build the Daimon-Infinity omni-modal dataset — Daimon Robotics, 2025, proprietary.
- [FreeTacMan](https://opendrivelab.com/FreeTacMan) - Robot-free Visuo-Tactile Data Collection System for Contact-rich Manipulation — OpenDriveLab et al., 2025, Apache-2.0 ([paper](https://arxiv.org/abs/2506.01941)).
- [Skill Capture Glove](https://www.sunday.ai/technology) - UMI-inspired wearable co-designed with Memo robot 3-finger gripper (shared geometry and sensor layout) — Sunday Robotics, 2025, proprietary.
- [Aero UMI](https://chestnut.bot/master-plan.html) - Wearable exoskeleton URDF-matched and tactile-matched to Chestnut's Aero Hand, with GAIN3D inpainting so factory demos are collected without the robot present — Chestnut Robotics, 2026, proprietary.
- [ART-Glove](https://linchangyi1.github.io/ART-Glove/) - 16 rigid functional surfaces with 22 anatomically aligned joints make hand-side contact geometry explicit — Carnegie Mellon University, 2026, open hardware ([paper](https://arxiv.org/abs/2606.16370)).
- [DAS Dex](https://www.genrobot.ai/products/dex) - 23-DoF wearable dexterous hand collector; sub-millimeter fingertip trajectories; 3D tactile at 0.05 N / 1 mm; 200 Hz output — GenRobot AI, 2026, proprietary.
- [DAS Dex 2.0](https://www.genrobot.ai/products/dex2) - Data glove with a 60 g side-mounted exoskeleton of 21 magnetic joint encoders and a 0.3 mm piezoresistive e-skin (980 tactile points per hand, 0.1 N minimum force); 150 g without the wrist camera — GenRobot AI, 2026, proprietary.
- [DEX-Mouse](https://arxiv.org/abs/2604.15013) - Calibration-free 6-DoF handheld interface with kinesthetic force feedback (<USD 150 BOM); forearm-mounted robot-hand configuration for robot-aligned data without morphological retargeting — Sogang University, 2026, open hardware.
- [DexEXO](https://dexexo-research.github.io/) - Wearability-first linkage exoskeleton with passive data-capture hand for hardware-level visual and kinematic alignment; hand lengths 140–217 mm without per-user calibration — UCLA, 2026 ([paper](https://arxiv.org/abs/2603.17323)).
- [DexViTac](https://arxiv.org/abs/2603.17851) - Portable visuo-tactile-kinematic collection with Manus mocap gloves, HIT LongLin-96 fingertip sensors, GoPro, and T265; kinematics-grounded tactile representation learning — Huazhong University of Science and Technology, 2026.
- [Grabette](https://github.com/pollen-robotics/grabette) - Robot-agnostic wearable hand capture on Raspberry Pi: synchronized fisheye RGB + OAK-D depth/IMU, finger joint encoders, on-device session UI, and a postprocess pipeline that runs SLAM then exports LeRobot datasets for policy learning — Pollen Robotics, 2026, Apache-2.0.
- [HandUMI](https://github.com/BrikHMP18/HandUMI) - Moves the collection interface onto the operator's hand: mounts on thumb and index/middle fingers, opens and closes with a natural pinch, measures gripper width directly with a servo encoder, and swaps detachable 3D-printed tips to retarget one wearable across different parallel-jaw robot grippers — RoboNet et al., 2026, Apache-2.0.
- [HiFi-UMI](https://cloud.simpleai.tech/simple-world-lab/hifi-umi/) - Head-mounted offline stereo-inertial SLAM with per-hand marker cubes yields 3 mm end-effector accuracy and natively measured inter-gripper relative pose — Simple AI (Simple World Lab), 2026, proprietary ([paper](https://arxiv.org/abs/2607.25895)).
- [MC-DexHand](https://manual-ai.github.io/MC-dex-hand/) - Self-buildable glove that shares finger linkages and contact surfaces with a matched robot hand, so its eight joint angles map one-to-one to the hand's eight actuated joints — Manual Cognition, 2026, partially open source ([paper](https://github.com/Manual-AI/MC-dex-hand/blob/main/docs/paper/mc-dex-hand-neurips2026.pdf), [code](https://github.com/Manual-AI/MC-dex-hand)).
- [Omnibody Hand](https://rewardai.com/blog/OM-1/) - 7-DoF wearable, built on DexCap, that records tactile, proximity, global-shutter in-hand video, and electromagnetic pose at natural human speed — Reward AI, 2026, proprietary.
- [Pixel-UMI](https://pixel-robot.com/pixel-umi/) - Hand-worn grippers and a depth-equipped VR headset matched to the Pixel robot, with scene reconstruction that turns human demos into collision-aware whole-body trajectories — Carnegie Mellon University, 2026 ([paper](https://arxiv.org/abs/2611.03647)).
- [PXCap III](https://paxini.com/us/ax/pxcap3) - 1:1 collection-execution isomorphism with PXDex III robotic hand — PaXini Tech, 2026, proprietary.
- [RealDexUMI](https://research.beingbeyond.com/realdexumi) - Shared dexterous end-effector module with in-hand vision and fingertip tactile sensing; zero-gap collection-to-deployment data via matched observations, contacts, and hand actions — BeingBeyond, 2026, proprietary ([paper](https://arxiv.org/abs/2606.06033)).
- [S1](https://www.origami-robotics.com/s1) - Soft glove that records 20 encoder joint angles and fingertip and palm pressure, and uses each angle as the position target for the matching robot-hand joint — Origami Robotics, 2026, proprietary.
- [SEED-UMI](https://tengbo-yu.github.io/SEED-UMI/) - Exoskeleton worn by both the person and a 20-DoF robot hand, so encoders and a wrist camera measure the same mechanism during collection and execution — Peking University et al., 2026 ([paper](https://arxiv.org/abs/2609.11753)).
- [TwinDEX](https://x2robot.com/en/pages/twindex) - Wearable three-finger, 9-DoF exoskeleton (7 active, 2 passive) paired with a matched robot hand for contact-rich collection without a robot in the loop — X Square Robot, 2026, proprietary.

## Wearable arms and exoskeletons

- [AirExo](https://airexo.github.io/) - Low-Cost Exoskeletons for Learning Whole-Arm Manipulation in the Wild — Shanghai Jiao Tong University et al., 2024, open hardware ([paper](https://arxiv.org/abs/2309.14975), [code](https://github.com/AirExo/collector)).
- [AirExo-2](https://airexo.tech/airexo2) - Visual adaptor, pseudo-robot demo conversion, RISE-2 policy integration — Shanghai Jiao Tong University et al., 2025, open hardware ([paper](https://arxiv.org/abs/2503.03081), [code](https://github.com/AirExo/AirExo-2)).
- [DexCap (DexRobot)](https://www.dex-robot.com/en/dexCap) - Wearable full-arm capture system — DexRobot, 2025, proprietary.
- [Exo-ViHa](https://exo-viha2025.github.io/) - 3D-printed forearm exoskeleton with interchangeable dexterous hands; T265 pose, wrist camera, and motion-capture glove; passive haptic feedback via exoskeleton contact — Tsinghua University, 2025 ([paper](https://arxiv.org/abs/2503.01543)).
- [PanTact](https://pantact.github.io/) - Snap-together FSR contact patches worn on the forearms and knees record where and when the body touches the scene, alongside bimanual UMI grippers and egocentric vision — Stanford University et al., 2026 ([paper](https://arxiv.org/abs/2610.12558)).
- [UME](https://ume-exo.github.io/) - 7-DoF upper-limb exoskeleton that records joint configuration and torque and returns the robot's joint torque to the operator; about USD 1900 in parts — Ant Group et al., 2026 ([paper](https://arxiv.org/abs/2606.14218)).
- [WT-UMI](https://wt-umi.github.io/WTUMI/) - Chest plate, forearm covers, and handheld GripTacs carry thin-film tactile arrays, and the same modules are worn by the demonstrator or mounted on the humanoid — Georgia Institute of Technology, 2026 ([paper](https://arxiv.org/abs/2606.13232), [code](https://github.com/wt-umi/WTUMI-Hardware)).

## Datasets

- [Open X-Embodiment (OXE)](https://robotics-transformer-x.github.io/) - Real / multi-embodiment — Google DeepMind + 34 labs — 1M+ trajectories, 527 tasks.
- [DROID](https://droid-dataset.github.io/) - Real / manipulation — Stanford + 13 institutions — 76K trajectories, 350 hours.
- [RoboMIND](https://x-humanoid-robomind.github.io/) - Real / multi-embodiment — Beijing Humanoid Center + PKU — 107K trajectories, 479 tasks.
- [AgiBot World Colosseo](https://agibot-world.com/) - Real / manipulation — AgiBot — 1M+ trajectories, 2976 hours, 217 tasks.
- [FastUMI-100K](https://github.com/MrKeee/FastUMI-100K) - Real / manipulation — Shanghai AI Lab — 100K+ trajectories, 600 hours, 54 tasks.
- [DexWild Dataset](https://huggingface.co/datasets/boardd/dexwild-dataset) - Real / dexterous — CMU — 9505 episodes, 33 hours.
- [Gen-EgoData](https://huggingface.co/datasets/genrobot2025/Gen-EgoData) - Real / egocentric — GenRobot — 20,000+ hours, 500 tasks.
- [10Kh-RealOmin-OpenData](https://huggingface.co/datasets/genrobot2025/10Kh-RealOmin-OpenData) - Real / manipulation — GenRobot — 13,000+ hours.
- [Genie Sim Synthetic](https://github.com/AgibotTech/genie_sim) - Simulation — AgiBot — 10,000+ hours, 200 tasks.
- [DAIMON Public Tactile](https://modelscope.cn/datasets/daimonrobotics/Daimon-Infinity) - Real / tactile — DAIMON Robotics — 10,000+ hours, 2000 tasks.
- [HiFi-UMI-2K](https://huggingface.co/datasets/simple-world-lab/HiFi-UMI-2K) - Real / robot-free manipulation — Simple AI (Simple World Lab) — 482K+ episodes, 2000 hours.
- [CLAMP Dataset](https://doi.org/10.7910/DVN/HNS2Z4) - Real / haptic — Cornell University (EmPRISE Lab) — 12.3M samples, 5357 objects, 25.1k touches.

## Standards and policy

- **MIIT Intelligent Data Collection Standard 1.0** (China, 2024-11) - Synchronization, format, labeling, quality grading of multimodal robot training data.
- **Shanghai Embodied Intelligence Plan** (China) - China's first comprehensive plan, R&D + shared infrastructure.
- **China 2nd Embodied AI Conference Roadmap** - 2025-2027: foundation/shared datasets/open middleware; 2028-2030: factory/logistics/elderly care pilots; Post-2030: generalization/mass-market.

## Talks and articles

- [Getting a Grip on Robotic Data Collection](https://www.youtube.com/watch?v=8Ip5ehvsUlk) - Video — RAI Institute, 2026-05-12 — Challenges in handheld data collection (transfer is hard when the robot gripper uses a different interface) and the Koala gripper approach of co-designing human and robot linkages.
- [A million hours of what?](https://www.origami-robotics.com/blog/a-million-hours-of-what) - Article — Origami Robotics, 2026-10-22 — How S1 records 20 encoder joint angles, fingertip and palm pressure, and wrist video on one timeline, and uses each angle as the position target for the matching robot-hand joint.
<!-- END LIST -->

## Web catalog

The list above is also browsable at **commissure-inc.github.io/Awesome-UMI**, a static Vite + React UI hosted on GitHub Pages with filters for form factor, tactile and force sensing, pose tracking, license, country, and commercialization stage. Device data is bundled at build time from `umi_devices_data.json`.

```bash
cd web
npm install
npm run dev
```

To preview with the same base path as GitHub Pages:

```bash
cd web
VITE_BASE_PATH=/Awesome-UMI/ npm run build
npm run preview
```

## Repository layout

| Path                                                         | Description                                                        |
| ------------------------------------------------------------ | ------------------------------------------------------------------ |
| [`umi_devices_data.json`](umi_devices_data.json)             | Catalog data, the single source of truth (CC BY 4.0)               |
| [`web/`](web/)                                               | Vite + React catalog UI                                            |
| [`scripts/generate-readme.mjs`](scripts/generate-readme.mjs) | Regenerates the list sections of this README from the catalog data |
| [`.github/workflows/`](.github/workflows/)                   | GitHub Pages deploy and README sync check                          |

## Contributing

New device submissions and corrections are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). You can use the *Contribute* tab on the web catalog to generate a submission JSON, or open an issue with the [add a device](https://github.com/commissure-inc/Awesome-UMI/issues/new?template=add_device.yml) or [request a correction](https://github.com/commissure-inc/Awesome-UMI/issues/new?template=correct_device.yml) template. All submissions are reviewed against public primary sources before publication.

Entries in the list above are generated from the catalog data, so edit `umi_devices_data.json` and rerun `node scripts/generate-readme.mjs` rather than editing the list by hand.

## License

| Scope                                  | License                      |
| -------------------------------------- | ---------------------------- |
| Code (`web/`, `scripts/`)              | [MIT](LICENSE)               |
| Catalog data (`umi_devices_data.json`) | [CC BY 4.0](LICENSE-DATA.md) |

If you use the catalog data, please follow the attribution example in the data license.

## Maintainer

[commissure, inc.](https://commissure.co.jp/)
