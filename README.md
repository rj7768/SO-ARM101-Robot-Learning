# SO-ARM101: Learning-Based Robotic Manipulation

**Independent Research Project | Ongoing**

This project investigates demonstration quality, spatial generalization, and grasping reliability in real-world imitation learning using the SO-ARM101 leader–follower robotic arm platform, LeRobot, and Action Chunking with Transformers (ACT).

Starting from an end-to-end imitation learning baseline, I progressively investigated failure cases, analyzed demonstration data and gripper behavior, refined the training dataset, and fine-tuned the policy in response to observed spatial weaknesses.

**Project resources:** [Research Log](docs/research_log.md) · [Experimental Videos](assets/videos/) · [Research Figures](results/)

## Research Highlights

| Metric | Baseline (V1) | Latest policy (V5) |
| :--- | ---: | ---: |
| Final grasp success (nine-position evaluation) | 11/27 (40.7%) | 26/27 (96.3%) |
| Training demonstrations | 50 | 127 |
| Optimization steps | 100K | 180K + 20K fine-tuning |

The final grasp success rate increased by **55.6 percentage points** across the recorded nine-position evaluations. V5 reused the V4-180K checkpoint and was fine-tuned on the expanded dataset rather than trained from scratch. These results describe performance under the evaluated task conditions; they do not isolate the effect of any individual intervention.

## Experimental Demonstrations

### Autonomous Pick-and-Place (V5)

Real-world autonomous manipulation using the trained
ACT policy, without human intervention.

https://github.com/user-attachments/assets/af302aec-4cf3-4dca-b46e-3e174702bfa4



## 1. Research Workflow and Policy Development

The research pipeline integrates hardware calibration, demonstration collection, data inspection, ACT training, real-world deployment, and failure analysis. Observed failures inform subsequent changes to the dataset and policy training configuration.

![SO-ARM101 imitation learning workflow](results/research_workflow.png)

*Figure 1. End-to-end imitation learning workflow with iterative evaluation and improvement.*

![V1–V5 model development](results/research_evolution.png)

*Figure 2. Evolution of the research from baseline establishment to targeted fine-tuning.*

| Version | Demonstrations | Training steps | Main research focus |
| :--- | ---: | :--- | :--- |
| V1 | 50 | 100K | Establish the imitation learning baseline |
| V2 | 50 | 100K | Recollect demonstrations and investigate spatial generalization |
| V3 | 20 | 40K | Investigate demonstration quality and gripper behavior |
| V4 | 97 | 180K | Filter and merge demonstrations; refine training and inference |
| V5 | 127 | +20K from V4 | Collect targeted demonstrations and fine-tune the existing policy |

## 2. Experimental Methodology

### Experimental platform and task

The platform uses an SO-ARM101 leader–follower system and an RGB camera. Teleoperation provides demonstrations containing visual observations, robot joint states, and commanded actions for ACT training. The task is to grasp a yellow cube from a designated pick region and transfer it to a fixed target container.

### Nine-position evaluation

To examine spatially uneven behavior, the cube is initialized at nine locations arranged in a 3 × 3 grid. Each location is evaluated three times, giving 27 trials per model in the nine-position comparison. Final grasp success includes successful retries within a trial. The grid in the figure illustrates the evaluation layout rather than a calibrated coordinate map.

<p align="center">
  <img src="results/evaluation_workspace.png" alt="Nine-position evaluation workspace" width="82%">
</p>

*Figure 3. Nine initial object positions within the designated pick region; the placement container remains fixed.*

### Demonstration datasets

Dataset development progressed from initial collection and recollection to gripper-focused investigation, demonstration filtering and merging, and targeted data collection. V5 incorporates 30 additional demonstrations into the 97-episode V4 dataset.

![Training demonstrations by model version](results/dataset_comparison.png)

*Figure 4. Number of training demonstration episodes per policy version. These datasets may overlap; the counts should not be summed to estimate unique demonstrations.*

## 3. Real-World Policy Performance

![Final grasp success by model version](results/policy_comparison.png)

*Figure 5. Final grasp success rates across the five policy versions, including successful retries.*

| Version | Successful trials | Failed trials | Final success rate |
| :--- | ---: | ---: | ---: |
| V1 · 100K | 11/27 | 16 | 40.7% |
| V2 · 100K | 12/27 | 15 | 44.4% |
| V3 · 40K | 12/27 | 15 | 44.4% |
| V4 · 180K | 22/27 | 5 | 81.5% |
| V5 · +20K | 26/27 | 1 | **96.3%** |

V2 and V3 achieved the same aggregate final success rate, although their spatial patterns differed. Performance improved substantially in V4 and again in V5, following changes to the demonstration datasets and policy training.

### Spatial generalization

![Final grasp success across nine test positions](results/spatial_generalization.png)

*Figure 6. Position-wise final grasp success rates. Each cell represents three trials: 0%, 33%, 67%, and 100% correspond to zero, one, two, and three successful trials, respectively.*

V1 showed failures across several positions, and V2 and V3 remained spatially inconsistent. V4 achieved three successful trials at seven of the nine positions but still struggled at the bottom-left and bottom-right locations. V5 achieved three successful trials at eight positions, with two successful trials at the top-left location.

The heatmaps reveal weaknesses that are not visible from aggregate success rates alone. The results indicate improved performance across the evaluated workspace, not necessarily generalization to unseen objects, environments, or positions outside the demonstration region.

The separate 40-trial V5 extended evaluation is described in the [research log](docs/research_log.md); it is not pooled with the 27-trial comparison reported here.

## 4. Failure Analysis and Demonstration Quality

### Representative grasp outcomes

![Representative grasp outcomes](results/failure_cases.png)

*Figure 7. Representative video frames showing a lifted cube, grasp misalignment, and limited gripper opening. A lifted cube illustrates successful grasping, not by itself completion of the entire pick-and-place task.*

Two recurring failure modes motivated further investigation: misalignment between the gripper and the cube, and insufficient gripper opening during the approach. These observations led me to examine the gripper trajectories in the demonstration data rather than relying solely on additional training.

### Gripper opening distribution

![Maximum gripper opening by demonstration](results/gripper_opening_distribution.png)

*Figure 8. Peak measured gripper position for individual demonstration episodes on the 0–100 position scale. Each dot is an episode; horizontal lines indicate medians. V5 new denotes only the 30 newly collected episodes.*

The V3 demonstrations exhibit the highest median peak gripper opening among the displayed groups, yet V3 did not improve the overall final success rate relative to V2. This suggests that a larger peak opening alone is insufficient as a measure of demonstration quality. Spatial coverage, motion consistency, and the timing of gripper opening and closure are also important candidates for further investigation.

The peak position is computed over the entire episode; it is not a direct measurement of the physical jaw aperture or necessarily the opening immediately before grasping.

### Commanded versus measured gripper position

![Commanded and measured gripper position](results/gripper_action_state.png)

*Figure 9. Example gripper trajectory from V3 episode 9, comparing the commanded action with the measured state on the 0–100 position scale.*

The measured gripper position generally follows the commanded trajectory, with a sustained discrepancy during approximately 7.8–11.2 s. During this interval the commanded position is close to 1, while the measured position remains near 13.

One possible explanation is physical obstruction during object grasping. This interpretation requires confirmation against the corresponding demonstration video. Mechanical friction, actuator dynamics, and control limits may also contribute. The discrepancy is not a direct measurement of contact force.

This observation motivates a potential future research question: can historical action–state discrepancies provide useful interaction-related information to a learning-based manipulation policy?

## 5. ACT Training and Fine-Tuning

![ACT training loss by model version](results/training_loss.png)

*Figure 10. Training loss on a logarithmic scale. V1 is shown for the available 80K–100K segment; V5 continues from the V4-180K checkpoint for an additional 20K optimization steps.*

The training curves show decreasing loss across the recorded training stages. V3 reaches a relatively low training loss with only 20 demonstrations, but its real-world final grasp success rate remains 44.4%. V5 achieves higher observed grasp success even though its terminal training loss is not the lowest among the models.

This illustrates why training loss alone is not sufficient to evaluate real-world manipulation reliability. Because dataset composition and training configurations differ between versions, the loss values are descriptive rather than a controlled comparison on a shared evaluation dataset.

## 6. Research Insights and Future Directions

The project has progressed from reproducing an imitation learning pipeline to investigating practical limitations in real-world robotic manipulation. The results motivate three directions:

- **Robust imitation learning:** evaluate demonstration quality beyond task completion and investigate learning from imperfect demonstrations.
- **Targeted data collection:** identify spatial weaknesses and investigate whether focused demonstration collection and fine-tuning can improve data efficiency under controlled comparisons.
- **Contact-aware manipulation:** investigate whether historical action–state discrepancies and, in future work, visual and tactile feedback can improve adaptation during physical interaction.

### Current limitations

The experiments focus on a single cube and a fixed pick-and-place task. The nine-position evaluation contains only three trials per position. Dataset composition, training duration, and inference settings change across versions, so the contribution of individual changes is not isolated. The current platform does not incorporate direct tactile or contact-force feedback, and performance outside the evaluated workspace remains to be systematically characterized.

The reported success rates describe grasp outcomes under the recorded evaluation protocol. A separate end-to-end placement-success metric would be required to distinguish grasp reliability from complete task performance.

## References and Acknowledgements

This independent project builds on the open-source LeRobot framework and the ACT method. My work focuses on hardware integration, demonstration collection and analysis, policy training, real-world evaluation, and iterative experimental improvement.

- [LeRobot — Hugging Face](https://github.com/huggingface/lerobot)
- [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware — ACT (Zhao et al., 2023)](https://arxiv.org/abs/2304.13705)

For detailed experimental observations and stage-by-stage research decisions, see the [Research Log](docs/research_log.md).
