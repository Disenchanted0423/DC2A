<h1 align="center">DC²A: Unifying Geometric Structure and Semantic Anchoring for Occluded Person Re-Identification</h1>

<p align="center">
  <img alt="arXiv — coming soon" src="https://img.shields.io/badge/arXiv-coming%20soon-b31b1b">
  <img alt="Code — coming soon" src="https://img.shields.io/badge/Code-coming%20soon-555555">
  <a href="https://github.com/Disenchanted0423/DC2A/raw/refs/heads/main/occ-duke-annotations.zip"><img alt="Download annotations" src="https://img.shields.io/badge/Annotations-download-16786b"></a>
  <a href="PROMPTS.md"><img alt="Annotation prompts" src="https://img.shields.io/badge/Prompts-Qwen3--VL-4056a1"></a>
</p>

<p align="center">
  Wenbo Zheng · Yuhao Wei · Shoudong Han<sup>✉</sup><br>
  Huazhong University of Science and Technology<br>
  <sub>✉ Corresponding author</sub>
</p>

<p align="center">
  <a href="#method">Method</a> · <a href="#annotation-pipeline">Annotation pipeline</a> · <a href="#results">Results</a> ·
  <a href="PROMPTS.md">Annotation prompts</a> · <a href="ANNOTATIONS.md">Occluded-Duke annotations</a>
</p>

When two people overlap in a crop, a visible sleeve or backpack may belong to either person. **DC²A (Depth-Consistent Conceptual Anchoring)** learns to group visual cues by relative depth and associate them with the target, the occluder or the background.

## Method

![DC²A framework showing depth-guided visual grouping and role-specific semantic anchoring](assets/framework.jpg)

1. **Group visible cues.** During training, Depth Anything V2 supplies near-to-far region supervision. Shared visual queries learn to group RGB patches in this order.
2. **Assign cues to roles.** Descriptions prepared with Qwen3-VL guide the target, occluder and background prompts as they attend to the grouped features. Visual and semantic reconstruction tie the two representations together.
3. **Retrieve from RGB.** At inference, we reuse a single embedding of *a photo of a person*. It reads the features of each new image without running the depth model or text encoder online.

## Annotation pipeline

![Four stages of DC²A annotation, from pedestrian detection and occlusion review to cross-view attribute unification](assets/annotation.jpg)

A pedestrian can be the target in one crop and an occluder in another. We keep the person's appearance consistent across views while assigning the role separately in each crop.

| Stage | Operation |
|:--|:--|
| 1 · Detection and appearance | GroundingDINO locates pedestrians. Qwen3-VL summarizes clothing and belongings across views of each training identity. |
| 2 · Occlusion judgment | Qwen3-VL proposes occlusion relations. Human review checks which person or object lies in front and corrects ambiguous overlaps. |
| 3 · Role descriptions | ReID-guided grouping and region cues help generate separate descriptions of the target, occluder and background. |
| 4 · Attribute unification | Cross-view evidence reconciles appearance descriptions while preserving each image’s occlusion state. |

[Read the prompts](PROMPTS.md) · [Explore the annotation format](ANNOTATIONS.md)

## Results

DC²A with cached inference. Values are mean ± standard deviation across three runs, in percent.

| Benchmark | Rank-1 | mAP |
|:--|--:|--:|
| **Occluded-Duke** | **74.84 ± 0.29** | **66.37 ± 0.32** |
| Occluded-ReID | 92.70 ± 0.36 | 90.53 ± 0.33 |
| P-DukeMTMC | 92.86 ± 0.23 | 84.32 ± 0.16 |
| Market-1501 | 95.95 ± 0.47 | 91.57 ± 0.48 |
| DukeMTMC-ReID | 91.94 ± 0.32 | 84.09 ± 0.34 |

For Occluded-ReID, we evaluate the Market-1501 model directly. All final models use 10 queries, 70% token retention and 20 density neighbors.

### Validation sensitivity

![Validation Rank-1 and mAP against query count, token retention and neighborhood size](assets/validation.png)

Each sweep varies one parameter at seed 1234 on identities held out from training. Read Occluded-Duke against the left axis and Market-1501 against the right. The vertical lines indicate sweep reference values, including 55% retention for Market-1501. Both final models use 70%.

## Per-image annotations

[Download annotations](https://github.com/Disenchanted0423/DC2A/raw/refs/heads/main/occ-duke-annotations.zip) · Training split only · Images excluded

The [annotation guide](ANNOTATIONS.md) explains how to match the role descriptions, occlusion labels and available boxes to 15,618 Occluded-Duke training images. The [three prompts](PROMPTS.md) cover cross-view appearance, occlusion judgment and role-specific descriptions.

For questions about the method or annotation format, please open a [GitHub issue](https://github.com/Disenchanted0423/DC2A/issues).
