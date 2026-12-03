<h1 align="center">Mauritius Reservoir Storage Behaviour Analysis</h1>

A reproducible principal component analysis of Mauritius' seven major reservoirs, based on official monthly water storage statistics for 2024–2025.

<p align="center">
  <a href="https://colab.research.google.com/drive/1QHv2MdJfkUNupQHUGMqw9dYct0OZpaX2"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a>
</p>

<h2 align="center">Research question</h2>

Can seven monthly reservoir storage series be represented by fewer principal components without losing most of their variation?

<h2 align="center">Results</h2>

<div align="center">
<table align="center">
  <thead>
    <tr>
      <th align="left">Measure</th>
      <th align="right">Result</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">Raw reservoir-month records</td>
      <td align="right">168 × 11</td>
    </tr>
    <tr>
      <td align="left">Monthly PCA matrix</td>
      <td align="right">24 × 7</td>
    </tr>
    <tr>
      <td align="left">Missing historical normals</td>
      <td align="right">48</td>
    </tr>
    <tr>
      <td align="left">Missing monthly PCA measurements</td>
      <td align="right">0</td>
    </tr>
    <tr>
      <td align="left">PC₁ explained variance</td>
      <td align="right">82.82%</td>
    </tr>
    <tr>
      <td align="left">PC₂ explained variance</td>
      <td align="right">11.26%</td>
    </tr>
    <tr>
      <td align="left">Variance retained</td>
      <td align="right"><strong>94.08%</strong></td>
    </tr>
    <tr>
      <td align="left">Variance discarded</td>
      <td align="right">5.92%</td>
    </tr>
    <tr>
      <td align="left">Features retained</td>
      <td align="right">2 of 7</td>
    </tr>
    <tr>
      <td align="left">Dimensionality reduction</td>
      <td align="right">71.43%</td>
    </tr>
  </tbody>
</table>
</div>

<h2 align="center">Data</h2>

Statistics Mauritius, *Energy and Water Statistics – Year 2025*, Issue 1929, released 5 June 2026. Table 14, printed pp. 20–21, is sourced from the Water Resources Commission. The 2025 figures are provisional.

[Official publication](https://statsmauritius.govmu.org/Documents/Statistics/ESI/2026/EI1929/Energy_Water_Yr25_050626.pdf)

The long-form CSV preserves mean, minimum, maximum, capacity, historical normal and source page. The 168 monthly mean values were checked against the published table. Historical normals on p. 20 precede their corresponding reservoir values; the source's Figure 15 supports the association. The corrected file contains 48 genuinely absent historical normals for Midlands Dam and Bagatelle Dam. These are structural gaps, not missing monthly observations. The raw data retains them, and the analysis does not invent a historical baseline.

Date and month are observation labels. Reservoir names are pivoted into seven distinct features rather than treated as ordinal codes. The seven mean-storage features are complete; a median-imputation step applies only if a monthly PCA feature is missing, and reports zero imputations for this dataset. The official all-reservoir aggregate is context, not an eighth feature.

<h2 align="center">Mathematics</h2>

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

<div align="center">
<table align="center">
  <thead>
    <tr>
      <th align="left">Component</th>
      <th align="right">Eigenvalue</th>
      <th align="right">Explained</th>
      <th align="right">Cumulative</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">PC₁</td>
      <td align="right">5.7974</td>
      <td align="right">82.82%</td>
      <td align="right">82.82%</td>
    </tr>
    <tr>
      <td align="left">PC₂</td>
      <td align="right">0.7880</td>
      <td align="right">11.26%</td>
      <td align="right">94.08%</td>
    </tr>
    <tr>
      <td align="left">PC₃</td>
      <td align="right">0.3263</td>
      <td align="right">4.66%</td>
      <td align="right">98.74%</td>
    </tr>
    <tr>
      <td align="left">PC₄</td>
      <td align="right">0.0512</td>
      <td align="right">0.73%</td>
      <td align="right">99.47%</td>
    </tr>
    <tr>
      <td align="left">PC₅</td>
      <td align="right">0.0249</td>
      <td align="right">0.36%</td>
      <td align="right">99.83%</td>
    </tr>
    <tr>
      <td align="left">PC₆</td>
      <td align="right">0.0094</td>
      <td align="right">0.13%</td>
      <td align="right">99.96%</td>
    </tr>
    <tr>
      <td align="left">PC₇</td>
      <td align="right">0.0027</td>
      <td align="right">0.04%</td>
      <td align="right">100.00%</td>
    </tr>
  </tbody>
</table>
</div>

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

The notebook checks orthogonality, the eigenpair equation, trace, score variance, covariance symmetry and reconstruction loss.

<h2 align="center">Worked example</h2>

![AI-generated handwritten-style illustration of centered-only PCA using Mare aux Vacoas and La Ferme measurements from January–March 2024](https://iili.io/onSJJ24.webp)

<h2 align="center">What the results show</h2>

- PC₁ explains 82.82% and its seven correlation loadings share a sign. PC₂ explains 11.26% and contrasts La Nicolière and La Ferme with Mare Longue and Mare aux Vacoas.
- Two components reach the 90% target. A 95% target would require three. The two-component approximation loses 5.92% of standardized variance, not 5.92% of the actual water volume.
- Reconstruction RMSE varies by reservoir: La Nicolière (7.68 percentage points) and La Ferme (7.38) have larger errors than the other five. Exact storage levels are still required for water-allocation decisions.
- The mean of the official all-reservoir monthly series declined from 80.33% in 2024 to 70.14% in 2025 (−10.18 percentage points, using unrounded means).

<h2 align="center">Performance</h2>

A seeded 50,000 × 7 synthetic matrix tests covariance at scale. Seven timed repetitions compare the median execution time of `np.cov` and chunked covariance. The maximum numerical difference is within floating-point precision. With 5,000-row blocks, temporary centered-array storage falls from 2.80 MB to 0.28 MB; the input array is still held in memory. Speed varies with hardware.

<h2 align="center">Implementation</h2>

PCA is implemented from scratch with **NumPy**. The notebook explicitly computes standardization, sample covariance, eigenpairs, explained variance, component selection, projection and reconstruction. Matplotlib handles visualization, and Python's standard library handles file selection and timing. No pandas, scikit-learn or SciPy is used.

The analytical dependencies in `requirements.txt` are:

```text
numpy
matplotlib
```

<h2 align="center">Limitations</h2>

- This study covers 24 monthly observations from January 2024 to December 2025. It describes changes over this period but does not establish long-term trends. The 2025 figures are provisional.
- Median imputation can retain observations with incomplete measurements, but imputed values remain estimates. No monthly storage measurements required imputation in this dataset. The 48 missing historical normals remain unfilled.
- Standardization equalizes sample variance across features; it does not remove skewness or outliers.
- PCA captures linear directions of variance and does not establish causal relationships.
- Component scores summarize multiple original reservoir measurements. After projection, the original feature-level detail is less directly visible.
- The PC1–PC2 visualization shows both retained components, representing 94.08% of total standardized variance. The remaining five components account for 5.92%.

<h2 align="center">Run</h2>

<h3 align="center">Local execution</h3>

```bash
git clone https://github.com/banituze/pca.git
cd pca
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open `notebook.ipynb` in your preferred Jupyter environment and run all cells from the repository root. If JupyterLab is not already installed, install and launch it separately:

```bash
python -m pip install jupyterlab
jupyter lab
```

The bundled long-form CSV in `data/` is used automatically when available. The wide CSV is provided for reference; it is not required to run PCA.

<h3 align="center">Google Colab</h3>

Open the notebook in [Google Colab](https://colab.research.google.com/drive/1QHv2MdJfkUNupQHUGMqw9dYct0OZpaX2) and run all cells. The notebook loads the long-form CSV directly from this GitHub repository when a local copy is unavailable.

<h2 align="center">Repository structure</h2>

```text
pca/
├── notebook.ipynb
├── requirements.txt
├── sheet.pdf
└── data/
    ├── mauritius_reservoir_monthly_2024_2025.csv
    └── mauritius_reservoir_monthly_wide_2024_2025.csv
```

<h2 align="center">Authors</h2>

<p align="center">
  <strong><a href="https://github.com/banituze">Winebald Banituze</a></strong><br>
  <strong><a href="https://github.com/kevin-azb">Kevin Ikuzwe</a></strong>
</p>
