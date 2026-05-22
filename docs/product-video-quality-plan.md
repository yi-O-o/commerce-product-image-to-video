# Product Video Quality Plan

This document captures the first-version plan for improving commerce product image-to-video quality. The goal is to reduce fake-looking output by protecting Product Fidelity before optimizing for motion or atmosphere.

## First-Version Scope

The first version focuses on eight changes:

1. Replace storyboard/key-frame confirmation with Product Anchor confirmation.
2. Use a Single Planning Pass for image understanding, Anchor Suggestions, Motion Downgrades, Generation Plan, and prompt drafts.
3. Show a Generation Plan before video generation.
4. Produce an English, sectioned Final Video Prompt instead of sending a raw user prompt.
5. Inject a Fidelity Guardrail and negative prompt into every generation.
6. Send the original image as the Veo starting image and confirmed Product Anchors as reference images.
7. Support only `16:9` and `9:16` output ratios.
8. Add optional Retry Feedback through an "input issues and retry" flow.

Second-version work is intentionally excluded from this scope: advanced anchor detection, automatic quality scoring, multi-candidate comparison, category-specific policies, and scene composite confirmation.

## Product Principles

Product Fidelity has priority over cinematic motion, dynamic scenes, and marketing atmosphere. A video that moves less but preserves the product is better than a more dramatic video that changes the product.

The default output should be a Low-Motion Product Video. The product should remain nearly stationary while the system uses subtle camera motion, lighting, background ambience, and human micro-motion to create life.

Background Preservation applies unless the user's Motion Brief explicitly asks for a background change. White-background products stay on white backgrounds by default.

## Proposed Flow

1. User uploads an image and enters a Motion Brief.
2. `POST /api/plan` runs the Single Planning Pass.
3. The app shows Anchor Suggestions and a Generation Plan.
4. User confirms or adjusts Product Anchors.
5. `POST /api/anchors/confirm` saves confirmed anchors for the `planId`.
6. `POST /api/generate` sends the original image, Product Anchors, Final Video Prompt, negative prompt, ratio, and resolution to Veo.
7. User reviews the video.
8. User either directly retries or uses Retry Feedback through "input issues and retry".

## Backend API Shape

### `POST /api/plan`

Runs the only planning-model call for a new image and Motion Brief.

Returns:

- `planId`
- `generationPlan`
- `anchorSuggestions`
- `finalVideoPromptDraft`
- `negativePromptDraft`
- `riskAssessment`

### `POST /api/anchors/confirm`

Does not call a planning model. Saves user-confirmed Product Anchors for the `planId`.

Accepts:

- `planId`
- `confirmedAnchors`

Each anchor should use relative coordinates:

```json
{
  "type": "product",
  "importance": "required",
  "box": {
    "x": 0.12,
    "y": 0.18,
    "width": 0.62,
    "height": 0.54
  }
}
```

Anchor types:

- `product`
- `logoText`
- `materialDetail`
- `contact`

Anchor importance:

- `required`
- `optional`

### `POST /api/generate`

Does not re-plan by default. Uses the existing `planId`, confirmed Product Anchors, prompt drafts, and any Retry Adjustment to call Veo.

If the user changes the image or Motion Brief, create a new plan instead of reusing the old one.

## Product Anchors

Product Anchors are original-image crops used to protect Product Fidelity. They are not storyboard frames and are not AI redraws.

Use at most three Product Anchors. Default to two:

1. Main product anchor.
2. The most important detail anchor, usually logo/text first, then material or hardware.

Show Anchor Suggestions to users before generation. A suggestion becomes a Product Anchor only after the user confirms or adjusts it.

## Generation Plan UI

The confirmation page should show understandable planning information, not raw prompts.

Show:

- Product Anchors.
- Fidelity priorities.
- Adopted motion.
- Motion Downgrades and reasons.
- Output mode.
- Output ratio preview.

Do not show in the main UI:

- Final English prompt.
- Negative prompt text.
- Raw planning JSON.
- Model request details.

## Prompt Pipeline

Use a Structured Prompt Pipeline instead of simple template concatenation.

The Single Planning Pass should produce structured planning output:

- Image understanding.
- Product details that must remain stable.
- Background type.
- Contact relationships.
- Anchor Suggestions.
- Motion Risk Assessment.
- Motion Downgrade.
- Generation Plan.
- Final Video Prompt draft.
- Negative prompt draft.

The Final Video Prompt sent to Veo should be English, sectioned natural language, not JSON.

Suggested structure:

```text
Create an 8-second fidelity-first product video from the provided image.

Product preservation:
Keep the exact product shape, proportions, logo/text, material texture, color, edges, and contact relationship unchanged. Do not reveal unseen sides or invent hidden details.

Allowed motion:
Use a slow camera dolly-in with subtle parallax. Add gentle lighting movement and minor background ambience. The product remains nearly stationary.

Subject-specific details:
Preserve [detected product details]. Keep [logo/material/contact] consistent with the Product Anchors.

Style:
Premium commerce video, natural physics, realistic lighting, clean product focus, no exaggerated cinematic effects.
```

## Negative Prompt

Always include a fixed negative prompt plus image-specific negatives.

Fixed negatives should cover:

- Warped product.
- Distorted logo.
- Changed text.
- Melting edges.
- Changing product shape.
- Floating product.
- Unstable contact relationship.
- Extra fingers.
- Unrealistic physics.
- Flickering background.
- Blurry branding.
- Plastic-like material when not present in the source.

Image-specific negatives should be derived from the planning result and Retry Feedback.

## Veo Input Strategy

Use the original image as the starting image.

Use confirmed Product Anchors as reference images.

Do not use `lastFrame` by default. Only use it if there is a trusted final frame requirement in a later version.

Use `1080p` when available.

Only support:

- `16:9`
- `9:16`

If the uploaded image does not match the output ratio, show a composition preview and let the user adjust the safe frame.

## Background Rules

If the Motion Brief does not ask to change the background, preserve the original background.

If the user asks for a background change, treat it as a Prompted Background Change:

- Express it only in the Final Video Prompt.
- Do not run a scene-composite workflow in this version.
- Do not promise exact background control.
- Do not allow the background request to override Product Fidelity.

## Retry Flow

Retry Feedback is optional.

Use these buttons:

- `Direct retry`
- `Input issues and retry`

The Chinese UI copy can be:

- `直接重试`
- `输入问题并重试`
- Dialog title: `哪里看起来不对？`
- Submit: `带着这些问题重试`

Retry Feedback should support tags plus optional free text.

Suggested tags:

- Product shape changed.
- Logo/text is wrong.
- Material/color changed.
- Edges melted or outline is unstable.
- Hand/person/pet intersects incorrectly.
- Background changed or drifted.
- Motion is too large.
- Image is blurry or details are unclear.

Free text should be classified and cleaned before it affects generation. It must not directly override the Final Video Prompt or Fidelity Guardrail.

## Retry Adjustment

A normal retry does not re-run the Single Planning Pass.

Retry Feedback creates a Retry Adjustment for the same Generation Plan:

- Strengthen relevant Fidelity Guardrails.
- Adjust the negative prompt.
- Lower motion intensity.
- Promote relevant Product Anchors to `required`.
- Switch to Static Atmosphere Mode when needed.

Re-run `POST /api/plan` only when the image or Motion Brief changes.

## Implementation Notes

Do not implement this by editing the current `dist` bundle. The maintainable path is to recover or add the original frontend source and backend API source, then implement the flow in source code.

The current deployment bundle calls `/api/analyze`, `/api/storyboard`, and `/api/generate`. The new product language should replace `storyboard` with Product Anchor and Generation Plan concepts. A compatibility route may exist temporarily, but new implementation should not expand the storyboard concept.
