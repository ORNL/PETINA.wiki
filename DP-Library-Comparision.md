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

## Implemented Algorithms Comparison

| Mechanism                 | PETINA | pure-LDP | SmartNoise | PyDP | IBM diffprivlib | Opacus |
| :------------------------ | :----: | :------: | :--------: | :--: | :-------------: | :----: |
| **Gaussian** | ✅     | ❌       | ✅         | ❌   | ✅             | ✅     |
| **Laplace** | ✅     | ❌       | ✅         | ✅   | ✅             | ❌     |
| **Renyi-Gaussian** | ✅     | ❌       | ✅         | ❌   | ✅             | ✅     |
| Exponential               | ✅     | ❌       | ❌         | ❌   | ✅             | ❌     |
| Above Threshold Sparse Vector Technique | ✅     | ❌       | ❌         | ❌   | ❌             | ❌     |
| Apple's [Count Mean Sketch (CMS / HCMS)] | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Apple's Sequence Fragment Puzzle algorithm | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Binary                    | ❌     | ❌       | ❌         | ❌   | ✅             | ❌     |
| Bingham                   | ❌     | ❌       | ❌         | ❌   | ✅             | ❌     |
| Direct Encoding / Generalised Randomised Response | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Discrete Laplace          | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Fast Local Hashing a heuristic variant of OLH | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| **Flip Coin** | ✅     | ❌       | ❌         | ❌   | ❌             | ❌     |
| Generic private sketching protocols (SketchResponse) | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Geometric                 | ❌     | ❌       | ❌         | ❌   | ✅             | ❌     |
| Geometric Laplace         | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Google's RAPPOR i.e DE combined with Bloom filters | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| [Hadamard Response]       | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Hadamard Mechanism        | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Histogram Encoding        | ✅     | ❌       | ❌         | ❌   | ❌             | ❌     |
| Local Hashing             | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Percentile Privacy        | ✅     | ❌       | ❌         | ❌   | ❌             | ❌     |
| Prefix Extending Method   | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Prunning                  | ✅     | ❌       | ❌         | ❌   | ❌             | ❌     |
| Prunning Adaptive         | ✅     | ❌       | ❌         | ❌   | ❌             | ❌     |
| Snapping                  | ❌     | ❌       | ❌         | ❌   | ✅             | ❌     |
| Staircase                 | ❌     | ❌       | ❌         | ❌   | ✅             | ❌     |
| TreeHistogram (by [Bassily et al]) | ❌     | ✅       | ❌         | ❌   | ❌             | ❌     |
| Vector                    | ❌     | ❌       | ❌         | ❌   | ✅             | ❌     |