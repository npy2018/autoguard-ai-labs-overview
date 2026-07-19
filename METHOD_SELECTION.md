# Core method selection

The original all-in-one architecture was split into independent repositories so each engineering claim can be tested separately.

## 1. Edge evidence capture

**Method:** deterministic safety triggers + tiny linear autoencoder + ring buffer.

**Reason:** the edge should preserve high-value evidence under tight compute budgets instead of attempting full cloud-grade OOD and root-cause analysis.

## 2. Fleet behavior drift

**Method:** contextual hierarchical fingerprints + Bayesian online changepoint detection + adaptive conformal p-values + optional Chronos backend.

**Reason:** OTA gray releases are affected by small samples, context imbalance, cold starts, and seasonal drift.

## 3. Grounded diagnostic agent

**Method:** bounded tool-use agent with typed API results and evidence URIs.

**Reason:** free-form multi-agent conversations can amplify hallucinations. Claims are accepted only when backed by resolvable log, replay, version, video, or historical-case evidence.

## 4. Counterfactual replay

**Method:** Bayesian experiment selection + parameter/module/object/environment intervention grades.

**Reason:** parameter and module interventions are more credible than pixel-level generated environments. Unsupported environment hypotheses produce a directed field-test task rather than a false causal conclusion.

## 5. End-to-end divergence

**Method:** trajectory distribution comparison + MC Dropout + latent CKA + Integrated Gradients.

**Reason:** end-to-end driving stacks do not expose stable perception/prediction/planning boundaries. The output should identify influential inputs and representation drift without inventing nonexistent module faults.
