# Research Log: SO-ARM101 Robotic Manipulation

**Independent Research Project | Ongoing**

This document records the iterative development and evaluation of a real-world imitation learning system using the SO-ARM101 robotic arm and Action Chunking with Transformers (ACT). The project has evolved from establishing a functional learning pipeline to investigating demonstration quality, spatial generalization, and manipulation reliability.

## 1. Research Background and Objectives

This project uses the SO-ARM101 leader–follower robotic arm platform, the LeRobot framework, and ACT to investigate real-world pick-and-place manipulation.

The initial objective was to establish an end-to-end imitation learning pipeline, including hardware configuration, teleoperation, demonstration collection, policy training, and real-world deployment. After establishing this baseline, the research focus gradually shifted toward understanding how demonstration quality, spatial coverage, training configurations, and inference strategies affect manipulation performance.

The main research questions are:

- How do the quality and quantity of demonstrations affect manipulation reliability?
- How does the spatial distribution of demonstrations influence policy generalization?
- How can data analysis, policy training, and inference adjustments improve grasping performance?
- Can targeted demonstration collection and policy fine-tuning improve performance in regions where an existing policy struggles?

## 2. Experimental Platform and Task Definition

The experimental platform consists of an SO-ARM101 leader–follower robotic arm system and an RGB camera. Human demonstrations are collected through teleoperation, including RGB observations, robot joint states, and action trajectories. An ACT policy is then trained to predict sequences of robot actions conditioned on visual observations and joint states.

The manipulation task is to grasp a yellow cube from a designated pick region and place it into a fixed target container. Following initial experiments at a reference object position, the cube's starting position is varied to evaluate spatial generalization.

### Experimental Setup

| Experimental platform | Top view |
| :---: | :---: |
| ![Experimental setup](../assets/experimental_setup.jpg) | ![Top view of the experimental setup](../assets/experimental_setup_top_view.jpg) |

### Task Workspace

![Pick-and-place task workspace](../assets/task_workspace.png)

*The designated pick region and target placement area.*

## 3. Overview of Policy Development

| Version | Demonstration episodes | Training steps | Main research focus |
| --- | ---: | ---: | --- |
| V1 | 50 | 100,000 | Baseline establishment |
| V2 | 50 | 100,000 | Demonstration recollection and spatial generalization |
| V3 | 20 | 40,000 | Demonstration quality and gripper behavior analysis |
| V4 | 97 | 180,000 | Dataset, training, and inference optimization |
| V5 | 127 | 20,000 additional steps | Targeted demonstration collection and fine-tuning |

V5 is initialized from the V4-180K checkpoint rather than trained from scratch. The version labels in this document follow the current V1–V5 naming convention.

## 4. V1 — Baseline Establishment

### Research Objective

Establish an end-to-end real-world imitation learning pipeline and evaluate the feasibility of applying ACT to the SO-ARM101 pick-and-place task.

### Main Work

- Configured the robotic arms, resolved communication issues, and calibrated the joints.
- Established stable leader–follower teleoperation.
- Collected 50 demonstration episodes using LeRobot.
- Trained an ACT policy for 100,000 steps.
- Deployed the trained policy and conducted real-world pick-and-place experiments.

### Experimental Observations

The policy was able to complete the basic manipulation task, but its autonomous performance was inconsistent. Several failure modes were observed:

- Grasp positions were sometimes misaligned with the actual object position.
- The direction of grasp misalignment varied across trials.
- Some trials required repeated grasping attempts before succeeding.
- The policy showed limited adaptation to changes in the initial object position.

### Stage Summary

V1 established the feasibility of the experimental pipeline. However, successful policy training alone did not guarantee reliable real-world manipulation.

The observed grasp misalignment and inconsistent performance motivated further investigation into demonstration quality and spatial coverage.

## 5. V2 — Demonstration Recollection and Spatial Generalization

### Research Objective

Investigate whether improving demonstration consistency and introducing variations in the initial object position can improve grasping reliability and spatial generalization.

### Main Work

- Recollected and organized 50 demonstration episodes.
- Worked toward greater consistency in demonstrated robot motions.
- Introduced demonstrations with different initial object positions.
- Trained an ACT policy for 100,000 steps.
- Conducted real-world evaluations at different initial object positions.

### Experimental Observations

The robot successfully completed the task at some initial positions, but performance varied substantially across the workspace.

In addition to grasp misalignment, the following behaviors were observed:

- Insufficient gripper opening during the approach to the object.
- Failure to securely grasp the object during gripper closure.
- Uneven success rates across different initial object positions.
- Repeated grasping attempts in some trials.

### Stage Summary

Recollecting demonstrations did not, by itself, produce reliable manipulation throughout the workspace. Gripper behavior emerged as an important factor associated with grasping failures.

This motivated a shift from focusing primarily on demonstration quantity toward examining demonstration quality and specific action characteristics.

## 6. V3 — Demonstration Quality and Gripper Behavior Analysis

### Research Objective

Investigate the relationship between demonstration quality and manipulation performance, with particular attention to abnormal gripper behavior.

### Main Work

- Used a dataset of 20 demonstration episodes to train an ACT policy.
- Trained the policy for 40,000 steps.
- Analyzed commanded gripper actions (`action`) and measured gripper states (`observation.state`).
- Examined maximum gripper opening values and action–state discrepancies.
- Conducted grasping experiments at different initial object positions.
- Investigated grasp misalignment, insufficient gripper opening, and repeated grasping attempts.

### Experimental Results

A nine-position spatial evaluation was conducted, with three trials per position and 27 trials in total.

| Metric | Result |
| --- | ---: |
| First-attempt success | 9/27 (33.33%) |
| Success after retry | 3/27 (11.11%) |
| Final success | 12/27 (44.44%) |
| Failure | 15/27 (55.56%) |

The policy performed relatively reliably at the central position, while substantial failures remained at several peripheral positions.

### Stage Summary

The gripper analysis provided a quantitative basis for further investigating possible failure mechanisms. However, V3 did not improve the overall final success rate relative to V2.

Because the two versions differed in dataset size, dataset composition, and training steps, the independent effect of each factor could not be determined. This stage highlighted the need to consider demonstration quality, dataset scale, and spatial coverage together rather than treating any single factor as sufficient.

## 7. V4 — Dataset and Policy Optimization

### Research Objective

Improve manipulation reliability and spatial generalization by expanding and refining the demonstration dataset, increasing the training duration, and adjusting inference parameters.

### Main Work

- Constructed a training dataset containing 97 demonstration episodes.
- Examined demonstration quality and dataset characteristics.
- Trained the ACT policy for 180,000 steps.
- Evaluated checkpoints from different training stages on the real robot.
- Compared the observed behavior under temporal ensembling coefficients of 0.01 and 0.05.
- Conducted a standardized nine-position spatial evaluation.

### Experimental Results

In a preliminary evaluation at the central position, the policy completed five consecutive pick-and-place trials successfully.

In the nine-position evaluation with a temporal ensembling coefficient of 0.01, 27 trials were conducted.

| Metric | Result |
| --- | ---: |
| First-attempt success | 18/27 (66.67%) |
| Success after retry | 4/27 (14.81%) |
| Final success | 22/27 (81.48%) |
| Failure | 5/27 (18.52%) |

Both first-attempt success and final success improved relative to the recorded V2 and V3 evaluations.

### Remaining Challenges

Despite the improvement in overall performance, the policy continued to exhibit spatially uneven behavior. In particular, failures remained in the lower portion of the pick region, including grasp misalignment and abnormal gripper behavior.

In some trials, the actual grasp position appeared to shift toward a more frequently demonstrated region. This observation suggests a possible relationship between the spatial distribution of the demonstrations and the learned policy's behavior, although the underlying mechanism requires further controlled investigation.

### Stage Summary

V4 demonstrated that the combined changes to the dataset, training duration, and inference configuration were associated with substantially improved manipulation performance in the recorded experiments.

The spatial evaluation also identified regions where the policy remained unreliable, providing a basis for targeted demonstration collection and fine-tuning in the next stage.

## 8. V5 — Targeted Demonstration Collection and Fine-tuning

### Research Objective

Investigate whether collecting additional demonstrations in response to the spatial weaknesses observed in V4 and fine-tuning the existing policy can improve manipulation performance.

### Main Work

- Collected 30 additional demonstration episodes.
- Expanded the dataset from 97 to 127 episodes.
- Initialized the policy using the V4-180K checkpoint.
- Fine-tuned the policy for an additional 20,000 steps using the expanded dataset.
- Conducted extended spatial evaluations and tests beyond the designated pick region.

### Experimental Results

In the nine-position grasp evaluation shown in the project figures, V5 achieved 26/27 final grasp successes (96.30%). Eight positions achieved 3/3 successes, and the upper-left position achieved 2/3. This is reported separately from the extended evaluation below.

In the recorded extended evaluation of 40 trials, the following results were obtained:

| Metric | Result |
| --- | ---: |
| First-attempt success | 36/40 (90.00%) |
| Success after retry | 2/40 (5.00%) |
| Final success | 38/40 (95.00%) |
| Failure | 2/40 (5.00%) |

At the upper-left position, six trials were conducted, with two first-attempt successes, two successes after retry, and two failures. The remaining 34 trials within the evaluated pick region were completed successfully on the first attempt.

These results indicate improved manipulation reliability within the evaluated workspace following demonstration expansion and policy fine-tuning. However, the 40-trial extended evaluation differs from the earlier 27-trial protocol and is therefore reported separately.

### Remaining Challenges

- Grasp misalignment was still observed in the upper-left region.
- Successful grasping at some positions appeared to depend on sufficient gripper opening.
- The policy could still fail when the object was placed outside the designated pick region.

### Stage Summary

The V5 experiments provide preliminary evidence that targeted demonstration collection combined with fine-tuning is a feasible approach to improving an existing manipulation policy under the current task conditions.

Rather than retraining from scratch, this approach reuses an existing checkpoint and incorporates additional demonstrations. Its potential advantages in data efficiency and training efficiency, however, require controlled comparisons with alternative data collection and training strategies.

The observed failures outside the designated pick region also highlight the remaining limits of the policy's spatial generalization.

## 9. Quantitative Evaluation Summary

### Phase I — Standardized Nine-Position Evaluation

The evaluation consists of nine initial object positions, with three trials per position. The final grasp success counts below follow the latest project figures. First-attempt and retry counts are retained from the existing research log where available; a dash indicates that the breakdown has not been confirmed here.

| Metric | V1-100K | V2-100K | V3-40K | V4-180K | V5 +20K |
| --- | ---: | ---: | ---: | ---: | ---: |
| Demonstration episodes | 50 | 50 | 20 | 97 | 127 |
| Total trials | 27 | 27 | 27 | 27 | 27 |
| First-attempt successes | — | 10 | 9 | 18 | — |
| Successes after retry | — | 2 | 3 | 4 | — |
| Final grasp successes | 11 | 12 | 12 | 22 | 26 |
| Failures | 16 | 15 | 15 | 5 | 1 |
| First-attempt success rate | — | 37.04% | 33.33% | 66.67% | — |
| Final grasp success rate | 40.74% | 44.44% | 44.44% | 81.48% | **96.30%** |

![Nine-position grasp evaluation](../results/spatial_generalization.png)

![Final grasp success by model version](../results/policy_comparison.png)

These figures report final grasp success, including successful retries, not independently verified full pick-and-place completion. The original trial logs have not been rechecked for this update.

### Phase II — Extended V5 Evaluation

| Metric | V5 |
| --- | ---: |
| Demonstration episodes | 127 |
| Additional fine-tuning steps | 20,000 |
| Total trials | 40 |
| First-attempt successes | 36 |
| Successes after retry | 2 |
| Final successes | 38 |
| Failures | 2 |
| First-attempt success rate | **90.00%** |
| Final success rate | **95.00%** |

### Evaluation Metrics

- **First-attempt success rate:** the number of trials meeting the recorded success criterion without a grasp retry, divided by the total number of trials.
- **Success-after-retry rate:** the number of trials meeting the recorded success criterion after an initial unsuccessful grasp attempt, divided by the total number of trials.
- **Final success rate:** the combined number of first-attempt successes and successes after retry, divided by the total number of trials.
- **Failure rate:** the number of unsuccessful trials, divided by the total number of trials.

> **Evaluation note:** Phase I and Phase II use different evaluation protocols and sample sizes. Their success rates should not be interpreted as a directly controlled comparison. The reported results are preliminary and specific to the current task and experimental conditions.

## 10. Key Findings and Research Insights

### Demonstration quality deserves systematic investigation

Gripper opening, grasp trajectories, and motion consistency are important characteristics to examine in human demonstrations. Analyzing these characteristics can help identify potentially problematic demonstrations and generate hypotheses about policy failures.

The current experiments motivate further investigation of demonstration quality, but do not yet establish its independent causal effect on policy performance.

### Spatial coverage matters for evaluating generalization

Manipulation performance varied substantially with the initial object position. A high success rate at a single reference position did not necessarily imply reliable performance throughout the workspace.

Spatially structured evaluations can help identify weak regions and guide subsequent demonstration collection. The relationship between demonstration density and generalization remains a subject for controlled investigation.

### Targeted data collection and fine-tuning are promising

The later experiments suggest that identifying policy weaknesses, collecting additional demonstrations, and fine-tuning an existing checkpoint can improve task performance under the evaluated conditions.

Further experiments are needed to determine whether targeted collection is more effective or data-efficient than uniform or random demonstration collection.

### Vision and joint states provide limited direct contact information

The current policy relies on RGB observations and robot joint states, without direct tactile or contact-force measurements. This limits the information explicitly available about physical contact and grasp stability.

The observed grasping failures motivate further research into whether multimodal feedback can improve contact-state estimation, error recovery, and adaptive manipulation. The benefits of tactile sensing have not yet been experimentally evaluated in this project.

## 11. Current Limitations

- Experiments are currently limited to a single object and a fixed pick-and-place task.
- Dataset composition, dataset size, training duration, and inference parameters vary across model versions, making it difficult to isolate their independent effects.
- Some evaluations involve a limited number of trials per position.
- The extended V5 evaluation is not directly comparable to the earlier standardized nine-position evaluations.
- Generalization across different objects, lighting conditions, backgrounds, and camera viewpoints has not been systematically evaluated.
- The current platform does not incorporate direct tactile or contact-force feedback.
- Robustness to imperfect demonstrations has not yet been tested through dedicated controlled experiments.

## 12. Future Research Directions

Building on the current experimental findings, future work will focus on:

- Demonstration quality assessment and automated data filtering.
- Robust imitation learning from imperfect demonstrations.
- Data-efficient learning of robotic manipulation policies.
- Failure-driven demonstration collection and iterative policy refinement.
- Visuotactile perception and sensor fusion.
- Contact-aware and adaptive robotic manipulation.

The long-term research goal is to investigate how manipulation policies can become less dependent on large quantities of high-quality demonstrations while improving their ability to perceive, respond to, and adapt to physical interactions in real-world environments.

## 13. Experimental Resources and References

- [Experimental images and videos](../assets/)
- [Project overview](../README.md)
- [Research figures](../results/)
- [LeRobot — open-source robot learning framework](https://github.com/huggingface/lerobot)
- [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware — ACT paper](https://arxiv.org/abs/2304.13705)

This project builds on the existing ACT algorithm and LeRobot framework. Its current contribution is an independent implementation, real-world evaluation, failure analysis, and iterative investigation of manipulation reliability on the SO-ARM101 platform, rather than a new learning algorithm.
