# Qwen3-VL annotation prompts

These three prompts accompany Figure B.1. They are used to prepare training descriptions offline.

## 1. Cross-view appearance

> Compare the marked person across the supplied views. Write one short summary of the upper and lower garments, shoes and carried items. Include colors, patterns and sleeve or hem length when visible.
>
> Use clearer views to verify details hidden in this frame. Separate stable traits from actions such as walking. Omit uncertain details and belongings of nearby people.

## 2. Occlusion judgment

> Inspect the target's outline where people or objects overlap. Use contour breaks and front-back order to decide whether anything blocks the target. Return None if only the boxes overlap.
>
> Identify the blocker, its relative position and the covered body part. Give a clothing cue for a person or name the object if clear. Flag uncertain depth order for review.

## 3. Role-specific descriptions

> Use the full frame and marked crops. Write one or two sentences per role. For the target, describe visible clothing and pose. Indicate which details come from other views of the same person.
>
> For the occluder, describe its appearance and position, or return None if absent. For the background, describe surfaces, structures and vegetation. Note any details obscured by blur.

[Back to DC²A](README.md)
