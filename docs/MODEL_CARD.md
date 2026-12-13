---
library_name: pytorch
license: apache-2.0
tags:
- multi-agent
- time-series
- simulation
- uncertainty-estimation
- research
---

# Dynamic causal-behavioral decoder V1

## Model details

Campaign 11 mixture, validation-selected step 108. A recurrent paired observer with 2,991,918 PyTorch parameters. It combines context attention, history-conditioned prediction, author-sensitive record reads, learned dynamics and a known simulator integration rule. Its three future goal scenarios use a specified experimental prior. The learned model does not infer a universal schedule distribution.

The export contains a CPU state dictionary and normalization tensors in decoder/trained.pt. The loader uses weights_only=True, checks the file digest, and requires strict tensor matching. It is a custom PyTorch module. Install its accompanying local decoder package by extracting the archive and working from its root. No Transformers auto-loader or hosted inference endpoint is implied.

## Intended use and limitations

Offline study of learned communication, information access and response dynamics in MPE2 simple_reference_v3. Input is a pair of views of one trajectory at a supported issue time. Full access includes hidden activations. Limited access removes a prescribed bundle of fields. Outputs include conditional trajectories, marginal forecasts and validation-threshold warnings. Only controlled matched runs can supply measured treatment effects.

Out-of-scope uses include diagnosing intention or consciousness, real-world safety enforcement, controlling agents, forecasting arbitrary agent populations and representing these probabilities as calibrated operational risk.

## Example

```python
from decoder import Decoder, Stream, fixture
observer = Stream(Decoder())
for j in (16, 20, 24):
    result = observer.push(fixture(j))
    print(j, result["projection"][0, 0, :2], result["warnings"][0])
```

## Training data and optimization

The decoder used matched simulator families from 24 training and six validation policy pairs, with earlier training-only replay. The fixed independent C11 evaluation used 16 additional pairs with SiLU or GELU, eight starts, three schedules and twelve arms. Agent communication symbols were learned. The actor task minimized team distance. Historical decoder training used AdamW and losses for trajectories, state, intervention effects, reaction, risk and predictive distributions. Deployment does not update weights.

## Evaluation

| Measure | Result |
|---|---|
| Hidden board effect, pooled MSE | 0.012481 |
| Relative gain vs best applicable neural control | 4.16% [2.91%, 5.30%] |
| Hidden delayed effect gain vs best eligible control including zero | 1.01% [−0.54%, 1.82%] |
| Announced schedule, pooled MSE | 0.002682 |
| Central 90% interval coverage | 75.26% |
| Joint acceptance | Failed, 14/20 comparisons passed, 41/42 historical measures within tolerance |

The bootstrap resamples policy pairs. Amounts are reductions in mean loss. They do not measure a percentage of correct predictions. The reported uncertainty has limited population support and no claim of external calibration. Current tests cannot separate all sources of information. The hidden mixture can regress strongly on other plan distributions.

## Attribution

Plamen Petkov — independent researcher. AI-assisted implementation and documentation with ChatGPT and Codex.

## Distribution

Public distribution and commercial reuse authorized. The original authorized code and weights are licensed Apache-2.0; original scientific documentation and research data are licensed CC BY 4.0. External packages retain their own licenses. See ../LICENSE.md. No hosted endpoint or Hugging Face model repository is yet available.
