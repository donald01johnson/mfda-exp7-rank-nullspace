# Experiment 7: Rank and Redundancy in a Sensor Matrix

**Course:** Mathematical Foundations for Data Analytics
**Session:** 8 - Matrix Rank, Null Space and Matrix Inverse
**Dataset:** NASA C-MAPSS Turbofan Engine Degradation (FD001)
**Language:** Python 3.12.3
**Status:** Notebook completed and validated; final GitHub release pending.

---

## 1. Overview

Modern engines contain numerous sensors measuring temperature,
pressure, rotational speed, fuel flow and other operating parameters.

However, not every sensor provides independent information.

Some sensors may remain constant, while others may be highly
correlated or nearly linearly dependent.

This experiment applies linear algebra to investigate sensor
redundancy and numerical stability using NASA C-MAPSS FD001 data.

A separate synthetic engineering calibration example demonstrates
matrix inversion and measurement-noise amplification.

## 2. Learning Objectives

Students will learn to:

1. Calculate matrix rank and identify independent columns.
2. Apply reduced row echelon form (RREF).
3. Determine the null space of a sensor matrix.
4. Verify the rank-nullity theorem.
5. Distinguish exact and near-linear dependence.
6. Use singular value decomposition (SVD) to determine numerical rank.
7. Investigate matrix conditioning.
8. Calculate and verify a calibration matrix inverse.
9. Solve engineering calibration equations.
10. Evaluate the effect of measurement noise on recovered quantities.

## 3. Dataset

**Source:** NASA C-MAPSS Turbofan Engine Degradation Dataset

**Subset:** FD001

| Property | Value |
|---|---:|
| Training observations | 20,631 |
| Training engines | 100 |
| Test observations | 13,096 |
| Test engines | 100 |
| Operational settings | 3 |
| Sensor measurements | 21 |
| Training dataset columns | 26 |
| Missing training values | 0 |

The dataset was reused from Experiment 8 and verified using SHA256
checksums.

The experiment uses the FD001 training data for matrix analysis.

The test and RUL files are available for future experiments but are
not required for the calculations in this notebook.

### Dataset Files

Place the following files in `data/raw/`:

- `train_FD001.txt`
- `test_FD001.txt`
- `RUL_FD001.txt`

Raw datasets are excluded from Git.

## 4. Mathematical Foundations

### 4.1 Matrix Rank

For a matrix:

\[
X \in \mathbb{R}^{m \times n}
\]

the rank represents the number of linearly independent columns.

A rank-deficient matrix contains exact linear dependencies.

### 4.2 Null Space

The null space is:

\[
\mathcal{N}(X)=\{v:Xv=0\}
\]

The rank-nullity theorem states:

\[
\operatorname{rank}(X)+\operatorname{nullity}(X)=n
\]

### 4.3 Singular Value Decomposition

\[
X=U\Sigma V^T
\]

The number of nonzero singular values determines the exact
matrix rank.

In numerical calculations, singular values are compared
against a tolerance.

### 4.4 Condition Number

For a full-rank matrix:

\[
\kappa_2(X)=\frac{\sigma_{\max}}{\sigma_{\min}}
\]

A large condition number indicates potential sensitivity
to measurement perturbations.

### 4.5 Matrix Inversion

For a square, invertible calibration matrix:

\[
Ax=b
\]

the solution is:

\[
x=A^{-1}b
\]

In numerical applications, directly solving the system using
`numpy.linalg.solve()` is generally preferable.

## 5. Notebook Structure

The notebook is organized into 10 blocks.

| Block | Topic |
|---|---|
| 1 | Introduction and mathematical foundations |
| 2 | Loading and verifying FD001 |
| 3 | Matrix rank, RREF and null-space demonstration |
| 4 | Identifying constant sensors |
| 5 | Numerical rank and SVD |
| 6 | Null-space basis and rank-nullity verification |
| 7 | Standardization and near-linear dependence |
| 8 | Matrix inversion and engineering calibration |
| 9 | Ill-conditioning and measurement noise |
| 10 | Engineering conclusions and experiment summary |

**Notebook:** `notebooks/exp7_rank_nullspace.ipynb`

The notebook was executed successfully from a fresh kernel.

All verification assertions passed.

## 6. Experimental Results

### 6.1 Constant Sensors

The FD001 dataset contains six constant sensor columns:

- s1
- s5
- s10
- s16
- s18
- s19

The remaining 15 sensors vary across engine cycles.

After centering, the six constant sensor columns become
numerically zero.

### 6.2 Matrix Rank and Nullity

| Matrix | Dimensions | Rank | Nullity |
|---|---|---:|---:|
| Raw sensor matrix | 20,631 x 21 | 16 | 5 |
| Centered sensor matrix | 20,631 x 21 | 15 | 6 |
| Variable-sensor matrix | 20,631 x 15 | 15 | 0 |

The centered matrix satisfies:

\[
15+6=21
\]

The six constant sensors account for the complete numerical
null space of the centered matrix.

The maximum absolute null-space residual was:

\[
5.329071 \times 10^{-15}
\]

This is consistent with floating-point rounding error.

### 6.3 Near-Linear Dependence

After standardizing the 15 variable sensors:

| Property | Result |
|---|---:|
| Largest singular value | 431.525870 |
| Smallest singular value | 24.574741 |
| Condition number of Z | 17.559732 |
| Condition number of correlation matrix R | 308.344195 |

The identity:

\[
\kappa(R)=\kappa(Z)^2
\]

was verified.

### 6.4 Sensor s9 and s14 Redundancy

The Pearson correlation between s9 and s14 was:

\[
r=0.963157
\]

The normalized difference:

\[
d=\frac{z_9-z_{14}}{\sqrt{2}}
\]

had variance:

\[
\operatorname{Var}(d)=0.036843
\]

This demonstrates near-linear dependence.

The sensors remain numerically independent but exhibit
strongly overlapping variation.

### 6.5 Matrix Inversion and Calibration

A synthetic 3 x 3 calibration matrix was constructed:

\[
A=
\begin{bmatrix}
1 & 0.10 & 0.05\\
0.05 & 1 & 0.10\\
0.02 & 0.05 & 1
\end{bmatrix}
\]

The matrix had:

- Rank: 3
- Determinant: 0.989325
- A valid inverse

The original physical quantities were:

\[
x=[10,5,2]^T
\]

Both explicit inversion and direct linear-system solution
recovered the original quantities correctly.

**Note:** This calibration example is synthetic and is not
a calibration model supplied with NASA C-MAPSS.

### 6.6 Ill-Conditioning and Measurement Noise

Two full-rank calibration matrices were compared.

| Property | Well-conditioned | Nearly singular |
|---|---:|---:|
| Matrix rank | 3 | 3 |
| Condition number | 1.236668 | 4002.000750 |
| Absolute recovery error | 0.015298 | 28.291343 |
| Relative measurement error | 0.1151% | 0.0664% |
| Relative solution error | 0.1347% | 249.09% |

The nearly singular matrix produced a very large recovery
error despite a small measurement perturbation.

The condition-number error bound was verified for both systems.

## 7. Engineering Conclusions

### Exact Redundancy

Six constant sensors become zero columns after centering.

These columns produce six numerical null-space directions.

### Near Redundancy

Sensors s9 and s14 exhibit strongly overlapping variation.

However, strong correlation does not imply exact linear
dependence.

### Numerical Stability

A full-rank matrix can still be poorly conditioned.

The nearly singular calibration example demonstrated
substantial measurement-noise amplification.

### Practical Implications

The results are relevant to:

- Sensor selection
- Engine health monitoring
- Fault diagnosis
- Calibration design
- Sensor fusion
- Predictive maintenance
- Regression and dimensionality reduction

Physical sensors should not be removed solely because
they are constant or highly correlated in this dataset.

Safety, diagnostic and operational requirements must
also be considered.

## 8. Generated Figures

### Null-Space Basis

![Null-space basis](figures/fig01_nullspace_basis.png)

The heatmap visualizes six independent null-space basis
vectors corresponding to the six constant sensors.

## 9. Project Structure

```text
mfda-exp7-rank-nullspace/
├── data/
│   ├── raw/
│   └── processed/
├── docs/
├── figures/
│   └── fig01_nullspace_basis.png
├── notebooks/
│   └── exp7_rank_nullspace.ipynb
├── mfda-rank/             # Local virtual environment (ignored)
├── requirements.txt
├── .gitignore
└── README.md
```

The instructor guide is maintained separately for personal
teaching use and is not included in this repository.

## 10. Reproducibility

### Clone the Repository

```bash
git clone git@github.com:donald01johnson/mfda-exp7-rank-nullspace.git

cd mfda-exp7-rank-nullspace
```

### Create the Python Environment

```bash
python3 -m venv mfda-rank

source mfda-rank/bin/activate
```

### Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Prepare the Dataset

Download NASA C-MAPSS FD001 from the official dataset
distribution and place the training file at:

```text
data/raw/train_FD001.txt
```

### Start JupyterLab

```bash
python -m jupyter lab
```

Open:

```text
notebooks/exp7_rank_nullspace.ipynb
```

Select the Python kernel from `mfda-rank`.

Use **Kernel > Restart Kernel and Run All Cells**.

All assertions should pass, and the null-space figure
should be generated.

## 11. Connections to Other Experiments

### Experiment 4: Sensor Correlation

Identified strongly correlated sensor pairs and
investigated redundancy using correlation matrices.

### Experiment 8: PCA for Engine Health Monitoring

Investigated eigenvalues, eigenvectors and principal
components of the FD001 sensor matrix.

### Experiment 9: Regression

Near-linear dependence can make regression coefficient
estimates sensitive to measurement noise.

### Experiment 12: RUL Prediction

Sensor selection and dimensionality reduction can support
remaining useful life prediction.

## 12. Project Status

- [x] Project structure created
- [x] Python environment verified
- [x] Dependencies installed
- [x] FD001 dataset copied and checksum verified
- [x] Initial Git checkpoint
- [x] Notebook Blocks 1-10 completed
- [x] All notebook cells executed successfully
- [x] Matrix rank and null-space results verified
- [x] Calibration and conditioning results verified
- [x] Null-space figure generated
- [x] Instructor guide prepared separately for private use
- [ ] Final GitHub commit and release tag

## 13. Repository

GitHub:

https://github.com/donald01johnson/mfda-exp7-rank-nullspace

---

**Experiment 7: Rank and Redundancy in a Sensor Matrix**

Mathematical Foundations for Data Analytics
