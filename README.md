# Cancer Risk Trajectory Explorer

[Open the live demo](https://limdaihwan.github.io/Horizon_EU_Bio/)

An English-language Virtual Human Twin research prototype for exploring how a synthetic classifier score changes across visits and projected scenarios. The demo uses generated data and runs entirely in the browser.

## Quick start

1. Choose a **Synthetic Patient**. The demo includes 12 examples.
2. Choose **Latest Visit** at month 0, 6, 12, or 18. Only visits up to that point contribute to the observed trajectory.
3. Choose a **Comparison Scenario**. Hold the latest values, continue at half the recent rate of change, or continue at 1.5× that rate. The reference curve continues the recent rate of change.
4. Compare the curves over the next 24 months. Expand **Trajectory Data** to inspect the numerical values. At month 0 the comparison scenarios coincide because there is no earlier visit from which to calculate a trend.

## Reading the results

- **Observed Inputs** scores the synthetic measurements available at each selected visit.
- **Continue Recent Trend** and **Comparison Scenario** apply different assumptions to the same starting state. Both are recalculated in six-month steps.
- Every plotted percentage is the same classifier score applied to the inputs at that time. The projection horizon is 24 months. The value at its endpoint does **not** estimate the cumulative chance of developing cancer within 24 months.

## How the model works

The synthetic dataset represents gut microbiome, systemic inflammation, and metabolic status as normalized numeric indicators. A regularized logistic regression uses the latest values and the differences from the preceding visit. The synthetic outcome is generated from the final visit. Earlier visit scores and projected scores illustrate model behavior. Each projected feature stays within its normalized range.

The app deterministically generates 900 training records and 350 separate evaluation records. It reports AUROC (ranking discrimination) and Brier score (mean squared error for probabilistic predictions, lower is better). The Brier reference assigns the training cohort's event rate to every evaluation record. The displayed metrics apply to synthetic final-visit records only.

## Research scope

This is a research demonstration using synthetic data. Outputs are illustrative and must not guide screening, diagnosis, referrals, or treatment. Projected changes do not establish effects of interventions. The current prototype models three indicator trajectories and does not simulate physiological interactions among organs.

For a study under **HORIZON-HLTH-2027-03-TOOL-04**, the next steps would include a longitudinal cohort linking pre-diagnostic measurements to cancer outcomes, a prespecified prediction horizon, external validation by institution, and integration with a validated patient-specific dynamic VHT model before evaluating clinical decision support.

## Deployment and maintenance

GitHub Pages serves the self-contained [index.html](index.html) from the root of the **main** branch. No build tooling, backend, API keys, or package installation are needed. The HTML also runs locally when opened in a browser.

After changing the HTML, check the repository’s **Actions** tab for a successful Pages deployment. Open the live demo, change the patient and visit, and confirm the score and chart update. Select two different scenarios at month 18 and confirm the comparison curve responds. If the site still shows an older version after deployment, reload it. Use this public repository for synthetic examples only.
