# SO-ARM101: Learning-Based Robotic Manipulation

**Independent Research Project | Ongoing**

## 1. Project Overview

This project investigates learning-based robotic 
manipulation using the SO-ARM101 leader–follower 
robotic arm platform and Action Chunking with 
Transformers (ACT).

The project aims to understand how demonstration 
quality, sensory information, and policy design 
influence the reliability and generalization of 
robotic manipulation.

## 2. Research Objectives

- Establish a real-world robotic imitation learning pipeline.
- Investigate the influence of demonstration quality on policy performance.
- Evaluate policy generalization under different initial object positions.
- Analyze failure modes in vision-based robotic manipulation.
- Explore potential approaches to improving manipulation reliability.

## 3. Hardware and Software

| Component | Configuration |
| --- | --- |
| Robot | SO-ARM101 Leader–Follower |
| Sensor | RGB Camera |
| Framework | LeRobot |
| Policy | ACT |
| Deep Learning | PyTorch |
| Task | Pick-and-Place |

## 4. Research Workflow

1. Hardware configuration and calibration
2. Leader–follower teleoperation
3. Demonstration data collection
4. Data quality analysis and filtering
5. ACT policy training
6. Real-world deployment and evaluation
7. Failure analysis and iterative improvement

## 5. Preliminary Results

- Established stable leader–follower teleoperation.
- Completed multiple iterations of demonstration 
  collection and policy training.
- Achieved 5/5 successful pick-and-place trials 
  at the central object position using the V5 policy.
- Conducted generalization experiments under 
  different initial object positions.
- Investigated gripper behavior, action prediction 
  errors, and temporal ensembling parameters.

Further systematic evaluation is ongoing.

## 6. Research Challenges

Current experiments have revealed several 
challenges:

- Sensitivity to demonstration quality.
- Limited spatial generalization.
- Inaccurate grasp positioning.
- Inconsistent gripper behavior.
- Limited sensory feedback during physical interaction.

These observations motivate further investigation 
into robust imitation learning and multimodal 
robot perception.

## 7. Future Research Directions

- Learning from imperfect demonstrations.
- Data-efficient imitation learning.
- Visuotactile sensor fusion.
- Contact-aware robotic manipulation.
- Adaptive learning-based control.

## 8. Acknowledgements

This project is built upon the open-source 
LeRobot framework and the ACT algorithm.

- [LeRobot](https://github.com/huggingface/lerobot)
- [ACT Paper](https://arxiv.org/abs/2304.13705)

## Project Status

Ongoing research and experimental evaluation.
