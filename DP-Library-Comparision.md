## Differential Privacy (DP) Libraries Comparison
### Overview of DP Libraries 
| Feature                 | PETINA | pure-LDP | SmartNoise | PyDP | IBM diffprivlib | Opacus |
| :---------------------- | :----: | :------: | :--------: | :--: | :-------------: | :----: |
| **Repo** | [Link](https://github.com/ORNL/PETINA) | [Link](https://github.com/Samuel-Maddock/pure-LDP) | [Link](https://github.com/opendp/smartnoise-sdk) | [Link](https://github.com/OpenMined/PyDP) | [Link](https://github.com/IBM/differential-privacy-library) | [Link](https://github.com/pytorch/opacus/tree/main) |
| **Last Activity on Repo** | Currently developing | 2 years ago | Last week | 10 months ago | 3 months ago | Last week |
| **Focus: Local DP?** | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| **Focus: Central DP?** | ✅     | ❌       | ✅         | ✅   | ✅             | ✅     |
| **Focus: DP-SGD (ML)?** | ❌     | ❌       | ❌         | ❌   | ✅             | ✅     |
| **Python Language** | ✅     | ✅       | ✅         | ✅   | ✅             | ✅     |
| **PyTorch Integration?**| ❌     | ❌       | ✅         | ❌   | ❌             | ✅     |
| **Integration with ML** | ---    | ---      | ✅         | ✅   | ---            | ✅     |
| **Can Users Include New Algorithms?** | --- | ✅ | ✅ | ✅ | --- | --- |

### Implemented Algorithms Comparison

| Mechanism | PETINA | pure-LDP | SmartNoise | PyDP | IBM diffprivlib | Opacus |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
|**Gaussian**|✅|❌|✅|❌|✅|✅|
|**Laplace**|✅|❌|✅|✅|✅|❌|
|**Renyi-Gaussian**|✅|❌|✅|❌|✅|✅|
|Exponential|✅|❌|❌|❌|✅|❌|
|Above Threshold Sparse Vector Technique|✅|❌|❌|❌|❌|❌|
|Apple's [Count Mean Sketch (CMS / HCMS)]|❌|✅|❌|❌|❌|❌|
|Apple's Sequence Fragment Puzzle algorithm|❌|✅|❌|❌|❌|❌|
|Binary|❌|❌|❌|❌|✅|❌|
|Bingham|❌|❌|❌|❌|✅|❌|
|Direct Encoding / Generalised Randomised Response|❌|✅|❌|❌|❌|❌|
|Discrete Laplace|❌|✅|❌|❌|❌|❌|
|Fast Local Hashing a heuristic variant of OLH|❌|✅|❌|❌|❌|❌|
|**Flip Coin**|✅|❌|❌|❌|❌|❌|
|Generic private sketching protocols (SketchResponse)|❌|✅|❌|❌|❌|❌|
|Geometric|❌|❌|❌|❌|✅|❌|
|Geometric Laplace|❌|✅|❌|❌|❌|❌|
|Google's RAPPOR i.e DE combined with Bloom filters|❌|✅|❌|❌|❌|❌|
|[Hadamard Response]|❌|✅|❌|❌|❌|❌|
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
|Metrics - Tool| PETINA | pure-LDP | SmartNoise | PyDP | IBM diffprivlib | Opacus |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
|Budget Accounting|✅|❌|❌|✅|✅|✅|
|IBM Budget Accountant|✅|❌|❌|✅|✅|❌|
|Meta Budget Accountant|❌|❌|❌|❌|❌|✅|
| **Specific Evaluation Metrics** | *Not explicitly documented as separate metrics* | - **Frequency Oracle:** MAE, MSE, MDAE, Largest/Smallest Error, Error over Top-K.<br>- **Heavy Hitter:** Precision, Recall, F1, TP/FP, Avg. Freq. Error, MSE over Top-K. | - **Accuracy Guarantees:** Measures like error bounds for mechanisms (Laplace/Gaussian).<br>- **Utility Trade-offs:** General utility analysis for various queries (SUM, COUNT, AVG, HISTOGRAM) and synthetic data generation. | - **Noise Confidence Interval:** Quantifies noise added for privacy budget.<br>- **Utility Metrics:** Error rate, threshold bounds, entropy relative errors, sensitivity indices for various queries (Sum, Mean, Standard Deviation). | - **Utility vs. Privacy:** Standard accuracy metrics (e.g., test accuracy for ML models) vs. epsilon/delta.<br>- **Bias & Variance:** For specific mechanisms. | - **Privacy Budget (ε, δ):** Tracked by PrivacyEngine.<br>- **Utility Metrics:** Often assessed by model performance (accuracy, loss) post-DP-SGD.<br>- **Calibration Metrics:** (Less common in direct Opacus API, more in Meta research) |
