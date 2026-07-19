# Integration path

The repositories are independent, but their contracts are compatible:

```text
edge-capture EventPacket
        ↓
fleet-drift context assessment
        ↓
grounded-diagnosis evidence-backed hypothesis
        ↓
counterfactual-lab experiment result
        ↓
release gate / regression workflow
```

For end-to-end driving stacks, `autoguard-e2e-divergence` contributes high-impact input regions, trajectory distribution drift, and latent representation drift as additional evidence to `autoguard-grounded-diagnosis`.

## Recommended competition demo

1. Edge Capture emits a hard-brake event packet.
2. Fleet Drift shows the new OTA cohort changed under matched rain/urban context.
3. Grounded Diagnosis queries logs, version changes, and paired replay evidence.
4. Counterfactual Lab chooses a parameter rollback experiment and updates the root-cause posterior.
5. E2E Divergence is shown as the alternate path for end-to-end models without module boundaries.
