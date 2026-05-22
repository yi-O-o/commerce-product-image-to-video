# Commerce Product Image-to-Video

This context describes the language used to evaluate and improve commerce product image-to-video generation quality.

## Language

**Product Fidelity**:
The degree to which the generated video preserves the original product's shape, material, logo, text, edges, and contact relationships.
_Avoid_: Realism, quality, premium feel

**Low-Motion Product Video**:
A product video that keeps the product nearly stationary while using subtle camera, light, background, or human micro-motion to create motion.
_Avoid_: Dynamic showcase, turntable video, full motion video

**Product Anchor**:
A crop from the original image that is shown to the user and used as a fidelity reference for preserving product appearance.
_Avoid_: Key frame, storyboard image, AI redraw

**Anchor Suggestion**:
A system-proposed crop that must be confirmed or adjusted by the user before it becomes a Product Anchor.
_Avoid_: Auto anchor, detected truth, final crop

**Motion Brief**:
The user's requested motion and atmosphere intent before it is reduced to a fidelity-safe generation instruction.
_Avoid_: Prompt, final instruction, script

**Motion Downgrade**:
A visible reduction of high-risk requested motion into safer motion that protects Product Fidelity.
_Avoid_: Rejection, failure, ignored request

**Fidelity-First Mode**:
The default generation mode that prioritizes Product Fidelity over motion intensity or cinematic novelty.
_Avoid_: Dynamic mode, creative mode, blockbuster mode

**Static Atmosphere Mode**:
A conservative generation mode with minimal subject motion, intended for complex products, white-background images, or logo-heavy products.
_Avoid_: Still image, no-motion mode

**Fidelity Guardrail**:
A fixed generation constraint that prevents product shape, material, logo, text, color, edges, or contact relationships from changing.
_Avoid_: Prompt hint, quality suggestion, style preference

**Structured Prompt Pipeline**:
A generation-planning flow that turns image understanding and the user's Motion Brief into a fidelity-safe final video instruction and negative prompt.
_Avoid_: Template prompt, direct prompt, prompt stuffing

**Generation Plan**:
The user-facing summary of Product Anchors, fidelity priorities, adopted motion, Motion Downgrades, and generation mode.
_Avoid_: Raw prompt, debug JSON, model request

**Final Video Prompt**:
The English, sectioned natural-language instruction sent to the video model after the Structured Prompt Pipeline completes.
_Avoid_: JSON prompt, user prompt, raw Motion Brief

**Single Planning Pass**:
One multimodal planning call that produces image understanding, Anchor Suggestions, Motion Downgrades, the Generation Plan, and prompt drafts for a generation.
_Avoid_: Multi-step model chain, repeated analysis, separate prompt calls

**Background Preservation**:
The rule that the original image background remains unchanged unless the user's Motion Brief explicitly asks to change it.
_Avoid_: Automatic scene upgrade, background beautification, implicit scene replacement

**Prompted Background Change**:
A user-requested background or atmosphere change expressed only through the final prompt, without a separate scene composite confirmation step.
_Avoid_: Scene composite, background replacement workflow, guaranteed scene control

**Retry Feedback**:
The user's structured report of fidelity problems from a generated video, used to adjust the next retry for the same plan.
_Avoid_: Satisfaction survey, training data, generic feedback

**Retry Adjustment**:
A targeted change to the next generation attempt based on Retry Feedback without re-planning the full Motion Brief.
_Avoid_: New plan, regenerated brief, full re-analysis

## Relationships

- **Product Fidelity** takes priority over cinematic motion and marketing atmosphere.
- A **Low-Motion Product Video** protects **Product Fidelity** by limiting product movement.
- A **Product Anchor** supports **Product Fidelity** by preserving evidence from the original image.
- An **Anchor Suggestion** becomes a **Product Anchor** only after user confirmation.
- A generation uses no more than three **Product Anchors**, with two as the default.
- A **Motion Brief** must be reduced to a fidelity-safe instruction before video generation.
- A **Motion Downgrade** must be shown before generation when requested motion risks **Product Fidelity**.
- **Fidelity-First Mode** is the default mode for **Low-Motion Product Video** generation.
- **Static Atmosphere Mode** is offered when even low motion may risk **Product Fidelity**.
- A **Fidelity Guardrail** is injected into every final video generation instruction.
- A **Structured Prompt Pipeline** reduces a **Motion Brief** into a final instruction that respects the **Fidelity Guardrail**.
- A **Generation Plan** is the visible confirmation output of the **Structured Prompt Pipeline**.
- A **Final Video Prompt** is written in English, sectioned natural language, not JSON.
- A **Single Planning Pass** produces the planning outputs reused by anchor confirmation, plan review, and generation.
- **Background Preservation** applies unless the **Motion Brief** explicitly requests a background change.
- A **Prompted Background Change** is allowed only when requested and must not override **Product Fidelity**.
- **Retry Feedback** affects the next retry for the same generation plan.
- A **Retry Adjustment** changes the next attempt without replacing the existing **Generation Plan**.

## Example dialogue

> **Dev:** "Should the video use a dramatic turntable motion if it makes the bag look more dynamic?"
> **Domain expert:** "No — **Product Fidelity** comes first, so the bag must not change shape, material, or logo."

> **Dev:** "If the user asks for a full body turn, should we generate it?"
> **Domain expert:** "Only if it can remain a **Low-Motion Product Video**; otherwise downgrade the action."

> **Dev:** "Will this anchor appear as a frame in the video?"
> **Domain expert:** "No — a **Product Anchor** is a fidelity reference, not a storyboard frame."

> **Dev:** "The model found a possible logo crop; can we use it directly?"
> **Domain expert:** "No — it is an **Anchor Suggestion** until the user confirms it."

> **Dev:** "The user asked for a dramatic orbit shot; should that be the final instruction?"
> **Domain expert:** "No — the **Motion Brief** should be reduced into a **Low-Motion Product Video** instruction."

> **Dev:** "Should we silently remove the requested spin?"
> **Domain expert:** "No — show a **Motion Downgrade** and explain that the spin risks **Product Fidelity**."

> **Dev:** "Should we offer a more dynamic mode?"
> **Domain expert:** "Not in the first version — use **Fidelity-First Mode**, with **Static Atmosphere Mode** for fragile products."

> **Dev:** "Can a user's motion request override product preservation?"
> **Domain expert:** "No — the **Fidelity Guardrail** always applies."

> **Dev:** "Can we just append 'keep the product unchanged' to the user prompt?"
> **Domain expert:** "No — use the **Structured Prompt Pipeline** so the instruction is planned around fidelity."

> **Dev:** "Should the user edit the final English prompt?"
> **Domain expert:** "No — show the **Generation Plan** and keep raw prompts for debugging."

> **Dev:** "Should the final Veo prompt be JSON so it is easier to parse?"
> **Domain expert:** "No — the **Final Video Prompt** should be sectioned English natural language."

> **Dev:** "Should each planning screen call the model again?"
> **Domain expert:** "No — use a **Single Planning Pass** and reuse its outputs."

> **Dev:** "Should a white-background product be moved into a richer scene by default?"
> **Domain expert:** "No — **Background Preservation** applies; white background stays white unless requested."

> **Dev:** "If the user asks for a street background, do we create a separate composite?"
> **Domain expert:** "No — this version uses **Prompted Background Change** only."

> **Dev:** "Is fake-looking feedback just for reporting?"
> **Domain expert:** "No — **Retry Feedback** must adjust the next retry."

> **Dev:** "Should retry run the whole planning step again?"
> **Domain expert:** "No — use a **Retry Adjustment** unless the image or **Motion Brief** changes."

## Flagged ambiguities

- "Fake" was used broadly; resolved: the first optimization target is **Product Fidelity**.
- "Movement" was used broadly; resolved: the default generation strategy is **Low-Motion Product Video**.
- "Key frame" implied a timeline frame; resolved: use **Product Anchor** for original-image fidelity crops.
- "Auto crop" implied model authority; resolved: use **Anchor Suggestion** for unconfirmed system-proposed crops.
- "Prompt" was overloaded between user input and model instruction; resolved: use **Motion Brief** for user intent.
- "Downgrade" is not a failure; resolved: **Motion Downgrade** is a visible fidelity protection step.
- "More dynamic" was rejected as a first-version mode; resolved: offer **Fidelity-First Mode** and **Static Atmosphere Mode**.
- "Prompt optimization" must not mean adding style words only; resolved: every final instruction includes a **Fidelity Guardrail**.
- "Prompt template" is too weak for varied commerce images; resolved: use a **Structured Prompt Pipeline**.
- "Confirmation page" should not expose raw prompts; resolved: show a **Generation Plan**.
- "Final prompt" is not the same as the user's input; resolved: use an English **Final Video Prompt**.
- "Split APIs" must not imply repeated model calls; resolved: use a **Single Planning Pass**.
- "White-background image" does not imply a scene change; resolved: use **Background Preservation** unless requested.
- "Background change" does not imply a scene-composite workflow in this version; resolved: use **Prompted Background Change**.
- "Feedback" is not a survey in this context; resolved: use **Retry Feedback** for retry adjustment.
- "Retry" is not a new plan by default; resolved: use **Retry Adjustment**.
