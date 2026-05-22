# Defer V2 automation until Fidelity-First V1 is validated

V2 will not introduce smarter Anchor Suggestions, automatic quality checks, multi-candidate comparison, category-specific policies, or richer background workflows until V1 has shipped and validated the Fidelity-First flow: Product Anchors, Single Planning Pass, Generation Plan confirmation, Fidelity Guardrails, constrained Veo ratios, original-image starting input, reference-image Product Anchors, and Retry Feedback. This preserves Product Fidelity as the system boundary before adding automation that could otherwise hide or amplify fake-looking output.

## Considered Options

- Build V2 automation immediately alongside V1.
- Ship V1 first, collect Retry Feedback and anchor-adjustment evidence, then add V2 automation.

We chose to ship V1 first because the current quality problem is not lack of automation; it is insufficient control over product preservation, motion risk, prompt structure, and Veo reference usage.

## Consequences

- V2 work must be driven by evidence from V1 usage, especially common Retry Feedback tags, frequently adjusted Product Anchor types, and product categories with recurring Product Fidelity failures.
- V2 must not add a general dynamic or creative mode that bypasses Fidelity-First Mode.
- Scene Composite or guaranteed background replacement remains out of scope unless a later ADR explicitly approves it.
- Automatic quality checks in V2 may warn or recommend retry, but must not claim full Product Fidelity judgment without another decision.
