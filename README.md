# Mauritius Reservoir Storage Behaviour Analysis

A reproducible principal component analysis of Mauritius' seven major reservoirs, based on official monthly water storage statistics for 2024–2025.

## Research question

Can seven monthly reservoir storage series be represented by fewer principal components without losing most of their variation?

## Results

| Measure | Result |
|---|---:|
| Raw reservoir-month records | 168 × 11 |
| Monthly PCA matrix | 24 × 7 |
| Missing historical normals | 48 |
| Missing monthly PCA measurements | 0 |
| PC₁ explained variance | 82.82% |
| PC₂ explained variance | 11.26% |
| Variance retained | **94.08%** |
| Variance discarded | 5.92% |
| Features retained | 2 of 7 |
| Dimensionality reduction | 71.43% |

## Data

Statistics Mauritius, *Energy and Water Statistics – Year 2025*, Issue 1929, released 5 June 2026. Table 14, printed pp. 20–21, is sourced from the Water Resources Commission. The 2025 figures are provisional.

[Official publication](https://statsmauritius.govmu.org/Documents/Statistics/ESI/2026/EI1929/Energy_Water_Yr25_050626.pdf)

The long-form CSV preserves mean, minimum, maximum, capacity, historical normal and source page. The 168 monthly mean values were checked against the published table. Historical normals on p. 20 precede their corresponding reservoir values; the source's Figure 15 supports the association. The corrected file contains 48 genuinely absent historical normals for Midlands Dam and Bagatelle Dam. These are structural gaps, not missing monthly observations. The raw data retains them, and the analysis does not invent a historical baseline.

Date and month are observation labels. Reservoir names are pivoted into seven distinct features rather than treated as ordinal codes. The seven mean-storage features are complete; a median-imputation step applies only if a monthly PCA feature is missing, and reports zero imputations for this dataset. The official all-reservoir aggregate is context, not an eighth feature.

## Mathematics

Let $X \in \mathbb{R}^{24 \times 7}$ be the matrix of monthly reservoir storage percentages, where $n = 24$ and $d = 7$.

**1 - Mean vector and centering**

$$
\mu_j=\frac{1}{n}\sum_{i=1}^n x_{ij},\qquad X_c=X-\mu
$$

**2 - Standardization**

$$
z_{ij}=\frac{(X_c)_{ij}}{s_j},\qquad s_j=\sqrt{\frac{\sum_{i=1}^n(x_{ij}-\mu_j)^2}{n-1}}
$$

The standardized matrix $Z$ is centered and has unit sample variance for each feature.

**3 - Sample covariance**

$$
C=\frac{Z^\top Z}{n-1}\in\mathbb{R}^{7\times7}
$$

For centered-only PCA, use $X_c$ in place of $Z$.

**4 - Eigenvalues and normalized eigenvectors**

$$
\det(C-\lambda I)=0,\qquad (C-\lambda_i I)v_i=0
$$

$$
u_i=\frac{v_i}{\|v_i\|_2},\qquad Cu_i=\lambda_i u_i
$$

$$
\lambda_1\geq\lambda_2\geq\cdots\geq\lambda_7,\qquad \sum_{i=1}^7\lambda_i=\mathrm{tr}(C)=7
$$

| Component | Eigenvalue | Explained | Cumulative |
|---|---:|---:|---:|
| PC₁ | 5.7974 | 82.82% | 82.82% |
| PC₂ | 0.7880 | 11.26% | 94.08% |
| PC₃ | 0.3263 | 4.66% | 98.74% |
| PC₄ | 0.0512 | 0.73% | 99.47% |
| PC₅ | 0.0249 | 0.36% | 99.83% |
| PC₆ | 0.0094 | 0.13% | 99.96% |
| PC₇ | 0.0027 | 0.04% | 100.00% |

**5 - Explained variance and selection**

$$
r_i=\frac{\lambda_i}{\sum_{j=1}^{7}\lambda_j},\qquad \mathrm{EV}_i=100r_i\%
$$

$$
\sum_{i=1}^{k-1}r_i \lt 0.90 \leq \sum_{i=1}^{k}r_i,\qquad k=2
$$

Here, $k$ is the smallest number of components that reaches the 90% cumulative variance target.

**6 - Projection and dimensionality reduction**

$$
P=[u_1\;u_2\;\cdots\;u_7],\qquad Y=ZP
$$

$$
P_r=[u_1\;u_2],\qquad Y_r=ZP_r\in\mathbb{R}^{24\times2}
$$

**7 - Reconstruction and information loss**

$$
\widehat X=(Y_rP_r^\top)\odot s+\mu
$$

$$
\frac{\|Z-Y_rP_r^\top\|_F^2}{\|Z\|_F^2}=1-\sum_{i=1}^k r_i\approx0.0592
$$

The notebook checks orthogonality, the eigenpair equation, trace, score variance, covariance symmetry and reconstruction loss. No scikit-learn, pandas or SciPy is used; Matplotlib renders the figures.

## Worked example

![Worked PCA calculation](https://iili.io/onkpYfp.webp)

## What the results show

- PC₁ explains 82.82% and its seven correlation loadings share a sign. PC₂ explains 11.26% and contrasts La Nicolière and La Ferme with Mare Longue and Mare aux Vacoas.
- Two components reach the 90% target. A 95% target would require three. The two-component approximation loses 5.92% of standardized variance, not 5.92% of the actual water volume.
- Reconstruction RMSE varies by reservoir: La Nicolière (7.68 percentage points) and La Ferme (7.38) have larger errors than the other five. Exact storage levels are still required for water-allocation decisions.
- The mean of the official all-reservoir monthly series declined from 80.33% in 2024 to 70.14% in 2025 (−10.18 percentage points, using unrounded means).

The study is exploratory: 24 monthly observations, seasonal dependence and provisional 2025 values. PCA describes linear co-variation, not causation or future storage. The group should verify and express its own assignment interpretations.

## Performance

A seeded 50,000 × 7 synthetic matrix tests covariance at scale. Seven timed repetitions compare the median execution time of `np.cov` and chunked covariance. The maximum numerical difference is within floating-point precision. With 5,000-row blocks, temporary centered-array storage falls from 2.80 MB to 0.28 MB; the input array is still held in memory. Speed varies with hardware.

## Run

```bash
git clone https://github.com/banituze/pca.git
cd pca
python -m pip install -r requirements.txt
```

Open `notebook.ipynb` in an existing Jupyter environment and run all cells. In Google Colab, open the notebook and run all cells. The notebook reads the CSVs in `data/` when available, or uses the Google Drive download links.

## Repository structure

```text
pca/
├── notebook.ipynb
├── requirements.txt
├── sheet.pdf
└── data/
    ├── mauritius_reservoir_monthly_2024_2025.csv
    └── mauritius_reservoir_monthly_wide_2024_2025.csv
```

## Authors

* [**Winebald Banituze**](https://github.com/banituze)
* [**Kevin Ikuzwe**](https://github.com/kevin-azb)
