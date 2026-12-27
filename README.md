# ES-PINN

**Environment Sensing-based Physics-Informed Neural Network for Spectral Reconstruction from RGB Images**

[![DOI: 10.1016/j.eswa.2026.132343](assets/doi_badge.svg)](https://doi.org/10.1016/j.eswa.2026.132343)

## Overview

ES-PINN is a spectral reflectance reconstruction framework designed for RGB observations acquired under variable and unknown illumination. The framework combines illuminant spectral estimation and physics-informed reflectance reconstruction.

<p align="center">
  <img src="assets/fig1_framework.jpg" alt="Overall architecture of ES-PINN, showing RSPDE illumination estimation and spectral reflectance reconstruction" width="90%">
</p>
<p align="center"><b>Overall framework.</b> RSPDE estimates the relative illuminant SPD from RGB observations, enabling physics-informed spectral reflectance reconstruction (published Fig. 1).</p>

- **Relative Spectral Power Distribution Estimation (RSPDE):** a Retinex-based illumination estimation method that combines simulated exposure variations, light-field phase modulation, LMS-weighted image fusion, and a Vision-LSTM regressor.
- **ES-PINN reconstruction:** a lightweight fully connected network that maps three-channel RGB observations to 31-band reflectance spectra (400–700 nm, 10 nm sampling interval). Training incorporates reflectance supervision and spectral imaging constraints.
- **Illuminant library:** relative spectral power distributions (SPDs) for 19 illuminants, with A, B, C, D50, D65, D90, E, and F2 selected for the principal benchmark experiments.

<p align="center">
  <img src="assets/fig3_illuminant_spds.png" alt="Relative spectral power distributions of A, B, C, D50, D65, D90, E, and F2 from 400 to 700 nm" width="75%">
</p>
<p align="center"><b>Illuminant library.</b> Relative SPDs of the eight selected illuminants over 400–700 nm, as shown in Fig. 3 of the paper.</p>


## Publication

Yuheng Wu, Guangyuan Wu, Chenlong Zhang, and Ronghao Liao.

*ES-PINN: Environment sensing-based physics-informed neural network for spectral reconstruction from RGB images.*

Expert Systems with Applications, Volume 321, Article 132343, 2026.

DOI: [10.1016/j.eswa.2026.132343](https://doi.org/10.1016/j.eswa.2026.132343).

## Repository status

The paper is published. This repository currently provides a preliminary MATLAB implementation and the illuminant SPD library. The full training and evaluation pipelines are not yet available; the current files do not constitute a complete reproduction package.

| File | Current role |
| --- | --- |
| `espinn.m` | Preliminary MATLAB reconstruction and illumination-processing script |
| `spectralLibrary.mat` | Illuminant SPD library |
| `README.md` | Project documentation |

The complete RSPDE training pipeline, model-loading instructions, auxiliary MATLAB functions, data preparation scripts, and reproduction commands will be added as they become available.

## Implementation environment (as reported in the paper)

- MATLAB R2024a: reconstruction and optical modulation components.
- PyTorch: RSPDE model training.
- Experimental hardware: NVIDIA GeForce RTX 3090 (24 GB), Intel Core i7-14700K, and 64 GB RAM.
- The paper describes environment-sensing and default-SPD operating modes. An SPD must be supplied manually when the RSPDE front end is disabled.

Exact dependency versions and minimal execution requirements will be checked against the original implementation before release.

## Datasets and evaluation

The published experiments use two groups of datasets:

- Spectral color samples: Munsell, Vrhel, and ColorChecker 24.
- Spectral images: NTIRE 2020, NTIRE 2022, and the David dataset.

The paper evaluates spectral numerical accuracy, spectral shape, color fidelity, and image quality using RMSE, GFC, SAM, MRAE, CIEDE2000, PSNR, and SSIM.

### Selected published results

The results below are reported in Tables 6, 7, and 10 of the paper. NTIRE results are averaged over eight illuminants, while David results are reported separately for three color temperatures. They have not yet been independently reproduced from the current public repository.

#### NTIRE 2020 (published Table 6)

| Method | RMSE ↓ | GFC ↑ | PSNR ↑ | SSIM ↑ |
| :--- | ---: | ---: | ---: | ---: |
| WBPI | 0.0541 | 0.9846 | 26.0946 | 0.8597 |
| RBF | 0.0547 | 0.9836 | 25.6501 | 0.8662 |
| WBCS | 0.0630 | 0.9714 | 25.2619 | 0.8249 |
| Liang | 0.0577 | 0.9731 | 24.9745 | 0.8460 |
| OCSS | 0.0635 | 0.9695 | 25.1319 | 0.8166 |
| Ref-L1 | 0.0586 | 0.9627 | 25.1943 | 0.8244 |
| SDT-RIA | 0.0632 | 0.9715 | 25.2354 | 0.8247 |
| Res-U | 0.0753 | 0.9438 | 23.1057 | 0.7628 |
| **ES-PINN (Ours)** | **0.0304** | **0.9918** | **30.2195** | **0.9118** |

#### NTIRE 2022 (published Table 7)

| Method | RMSE ↓ | GFC ↑ | PSNR ↑ | SSIM ↑ |
| :--- | ---: | ---: | ---: | ---: |
| WBPI | 0.0460 | 0.9621 | 25.8216 | 0.8557 |
| RBF | 0.0490 | 0.9524 | 25.1820 | 0.8364 |
| WBCS | 0.0410 | 0.9714 | 27.7183 | 0.8550 |
| Liang | 0.0622 | 0.9157 | 23.2030 | 0.7466 |
| OCSS | 0.0400 | 0.9711 | 28.0883 | 0.8167 |
| Ref-L1 | 0.0537 | 0.9417 | 27.4854 | 0.8187 |
| SDT-RIA | 0.0414 | 0.9713 | 27.5888 | 0.8525 |
| Res-U | 0.0483 | 0.9507 | 26.2128 | 0.7994 |
| **ES-PINN (Ours)** | **0.0293** | **0.9787** | **30.4033** | **0.8618** |

Bold values indicate the best reported result for each metric within the corresponding table. Under the eight-illuminant evaluation protocol, ES-PINN achieves the best reported results across all four metrics on both datasets.

#### David (published Table 10)

The David dataset evaluates the reconstruction performance under three distinct illumination conditions. Results are grouped by illuminant.

**4000 K**

| Method | RMSE ↓ | GFC ↑ | ΔE₀₀ ↓ |
| :--- | ---: | ---: | ---: |
| WBPI | 0.0627 | 0.9235 | 4.5605 |
| RBF | 0.0708 | 0.9069 | 4.7433 |
| WBCS | 0.0622 | 0.9156 | 4.1752 |
| Liang | 0.1215 | 0.8681 | 4.7554 |
| OCSS | 0.0608 | 0.9130 | 4.1650 |
| Ref-L1 | 0.0611 | 0.9097 | 4.1676 |
| SDT-RIA | 0.0627 | 0.9122 | 4.1523 |
| Res-U | 0.0741 | 0.8814 | 5.8020 |
| **ES-PINN (Ours)** | **0.0375** | **0.9292** | **2.5982** |

**6500 K**

| Method | RMSE ↓ | GFC ↑ | ΔE₀₀ ↓ |
| :--- | ---: | ---: | ---: |
| WBPI | 0.0687 | 0.9235 | 4.7579 |
| RBF | 0.0744 | 0.9111 | 4.8655 |
| WBCS | 0.0525 | 0.9374 | 2.6243 |
| Liang | 0.1207 | 0.8838 | 4.7985 |
| OCSS | 0.0521 | 0.9374 | 2.6210 |
| Ref-L1 | 0.0541 | 0.9419 | 2.6114 |
| SDT-RIA | 0.0529 | 0.9361 | 2.6326 |
| Res-U | 0.0415 | 0.9423 | 3.0312 |
| **ES-PINN (Ours)** | **0.0317** | **0.9426** | **1.3676** |

**25000 K**

| Method | RMSE ↓ | GFC ↑ | ΔE₀₀ ↓ |
| :--- | ---: | ---: | ---: |
| WBPI | 0.0675 | 0.9223 | 4.8705 |
| RBF | 0.0693 | 0.9078 | 4.8794 |
| WBCS | 0.0908 | 0.9088 | 6.5821 |
| Liang | 0.0902 | 0.8640 | 4.8680 |
| OCSS | 0.0918 | 0.9063 | 6.5797 |
| Ref-L1 | 0.0879 | 0.9054 | 6.5871 |
| SDT-RIA | 0.0912 | 0.9063 | 6.5860 |
| Res-U | 0.0964 | 0.8795 | 4.2455 |
| **ES-PINN (Ours)** | **0.0470** | **0.9362** | **3.1889** |

ES-PINN obtains the best reported RMSE, GFC, and color difference for all three evaluated illumination conditions.

#### Visual comparison

The spatial RMSE maps below compare ES-PINN (labeled **Proposed**) with eight reconstruction methods under two illumination conditions. Lower RMSE values correspond to cooler colors. The maps complement the aggregate metrics above by showing where reconstruction errors occur within individual scenes.

<p align="center">
  <img src="assets/fig8_ntire_rmse.jpg" alt="Spatial RMSE comparison on NTIRE 2020 under illuminant D90" width="100%">
</p>
<p align="center"><b>NTIRE 2020 (D90).</b> The published Fig. 8 compares spatial RMSE across nine methods for a scene containing a bicycle.</p>

<p align="center">
  <img src="assets/fig9_ntire_rmse.jpg" alt="Spatial RMSE comparison on NTIRE 2022 under illuminant E" width="100%">
</p>
<p align="center"><b>NTIRE 2022 (E).</b> The published Fig. 9 compares spatial RMSE across nine methods for a scene containing vegetation.</p>

<p align="center">
  <img src="assets/fig11_david_spectral_curves.jpg" alt="Reconstructed spectral curves of two selected pixels in David image hsi_5 under 6500 K illumination" width="100%">
</p>
<p align="center"><b>David (6500 K).</b> RGB input and reconstructed spectral curves at two representative pixels, as shown in published Fig. 11.</p>

<p align="center">
  <img src="assets/fig12_david_rmse.jpg" alt="Spatial RMSE comparison on David under 25000 K illumination" width="100%">
</p>
<p align="center"><b>David (25000 K).</b> Spatial RMSE comparison across nine methods for a rock scene under an extreme color temperature (published Fig. 12).</p>

Figures 1, 3, 8, 9, 11, and 12 are from Wu et al., *Expert Systems with Applications*, 321, 132343 (2026), [DOI: 10.1016/j.eswa.2026.132343](https://doi.org/10.1016/j.eswa.2026.132343). The figures are presented with attribution to the original publication. Rights in the figures remain with their respective holders.

The discussion in the paper identifies limitations for strongly specular surfaces and a trade-off between adaptation to unknown illuminants and computation time.

## Data and licensing

The publication states that data are available on request. Follow the original datasets' terms when obtaining or redistributing data. A code license will be specified with the full code release. Third-party datasets and assets remain subject to their respective terms.

## Citation

If this research is useful to your work, please cite:

```bibtex
@article{wu2026espinn,
  title   = {ES-PINN: Environment sensing-based physics-informed neural network for spectral reconstruction from RGB images},
  author  = {Wu, Yuheng and Wu, Guangyuan and Zhang, Chenlong and Liao, Ronghao},
  journal = {Expert Systems with Applications},
  volume  = {321},
  pages   = {132343},
  year    = {2026},
  doi     = {10.1016/j.eswa.2026.132343}
}
```
