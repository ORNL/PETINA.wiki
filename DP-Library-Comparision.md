
### Overview of DP Libraries 
| Feature                 | PETINA | SmartNoise | PyDP | IBM diffprivlib | Opacus |
| :---------------------- | :----: | :--------: | :--: | :-------------: | :----: |
| **Repo** | [Link](https://github.com/ORNL/PETINA) |[Link](https://github.com/opendp/smartnoise-sdk) | [Link](https://github.com/OpenMined/PyDP) | [Link](https://github.com/IBM/differential-privacy-library) | [Link](https://github.com/pytorch/opacus/tree/main) |
| **Last Activity on Repo** | Currently developing | Last week | 10 months ago | 3 months ago | Last week |
| **Focus: Central DP?** | ✅      | ✅         | ✅   | ✅             | ✅     |
| **Python Language** | ✅        | ✅         | ✅   | ✅             | ✅     |
| **PyTorch Integration?**| ✅       | ✅         | ❌   | ❌             | ✅     |
| **Integration with ML** | ✅    | ✅         | ✅   | ✅            | ✅     |
| **Can Users Include New Algorithms?** | ✅  | ✅ | ✅ | --- | --- |

### Implemented Algorithms Comparison

| Mechanism | PETINA  | SmartNoise | PyDP | IBM diffprivlib | Opacus |
|:---|:---:|:---:|:---:|:---:|:---:|
|**Gaussian**|✅|✅|❌|✅|✅|
|**Laplace**|✅|✅|✅|✅|❌|
|**Renyi-Gaussian**|✅|✅|❌|✅|✅|
|Exponential|✅|❌|❌|✅|❌|
|Above Threshold Sparse Vector Technique|✅|❌|❌|❌|❌|
|Apple's [Count Mean Sketch (CMS / HCMS)]|❌|❌|❌|❌|❌|
|Apple's Sequence Fragment Puzzle algorithm|❌|❌|❌|❌|❌|
|Binary|❌|❌|❌|✅|❌|
|Bingham|❌|❌|❌|✅|❌|
|CountSketch|✅|❌|❌|❌|❌|❌|
|Direct Encoding / Generalised Randomised Response|❌|❌|❌|❌|❌|
|Discrete Laplace|❌|❌|❌|❌|❌|
|Dynamic Optimization|✅|❌|❌|❌|❌|
|Fast Local Hashing a heuristic variant of OLH|❌|❌|❌|❌|❌|
|Flip Coin|❌|❌|❌|❌|❌|
|Generic private sketching protocols (SketchResponse)|❌|❌|❌|❌|❌|
|Geometric|❌|❌|❌|✅|❌|
|Geometric Laplace|❌|❌|❌|❌|❌|
|Google's RAPPOR i.e DE combined with Bloom filters|❌|✅|❌|❌|❌|❌|
|Hadamard Response|❌|✅|❌|❌|❌|❌|
|Hadamard Mechanism|❌|✅|❌|❌|❌|❌|
|Histogram Encoding|✅|❌|❌|❌|❌|❌|
|Local Hashing|❌|✅|❌|❌|❌|❌|
|Percentile Privacy|✅|❌|❌|❌|❌|❌|
|Prefix Extending Method|❌|✅|❌|❌|❌|❌|
|Prunning|✅|❌|❌|❌|❌|❌|
|Prunning Adaptive|✅|❌|❌|❌|❌|❌|
|Snapping|❌|❌|❌|❌|✅|❌|
|Staircase|❌|❌|❌|❌|✅|❌|
|TreeHistogram (by [Bassily et al])|❌|✅|❌|❌|❌|❌|
|Vector|❌|❌|❌|❌|✅|❌|

### Metrics - Evaluation
Metrics / Tool | PETINA | SmartNoise | PyDP | IBM diffprivlib | Opacus
-- | -- | -- | -- | -- | --
Budget Accounting | ✅ | ❌ | ✅ | ✅ | ✅
IBM Budget Accountant | ✅ | ❌ | ✅ | ✅ | ❌
Meta Budget Accountant | ✅ | ❌ | ❌ | ❌ | ✅
Specific Evaluation Metrics | - IBM-style Accounting (centralized).<br>- Opacus-style Accounting: GDP, RDP, PRV methods. | - Accuracy Guarantees: Error bounds for Laplace/Gaussian.<br>- Utility Trade-offs: SUM, COUNT, AVG, HISTOGRAM, synthetic data. | - Noise Confidence Intervals: Quantifies noise for privacy budget.<br>- Utility Metrics: Error rate, entropy, relative errors, sensitivity indices (Sum, Mean, Std). | - Utility vs. Privacy: Accuracy vs. ε/δ trade-off.<br>- Bias & Variance: Analysis for specific mechanisms. | - Privacy Budget (ε, δ): Tracked via PrivacyEngine.<br>- Utility Metrics: Accuracy/loss after DP-SGD.<br>- Calibration Metrics: Limited, more in Meta research.

</body></html>