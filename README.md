# Perihelion — PS Cosmology

### Measuring Dark Energy with Type Ia Supernovae: Bayesian Parameter Inference from Pantheon+

This project investigates the expansion history of the Universe and the nature of dark energy using the **Pantheon+ Type Ia Supernova dataset**.

The primary objective is to constrain cosmological parameters through numerical modelling, statistical inference, and Bayesian analysis. Two cosmological models are investigated: **Lambda Cold Dark Matter (\(\Lambda\)CDM)** and **wCDM**, an extension in which the dark energy equation-of-state parameter is allowed to vary.

---

## 1. Project Overview

Type Ia supernovae act as standardizable candles in observational cosmology. Their observed apparent magnitudes, together with their redshifts, provide information about luminosity distances and the expansion history of the Universe.

This project aims to constrain:

- Matter density parameter, \(\Omega_m\).
- Nuisance parameter, \(\mathcal{M}\).
- Dark energy equation-of-state parameter, \(w\).

The analysis progresses from the standard flat \(\Lambda\)CDM model to flat wCDM, using likelihood-based optimization, posterior estimation, and Markov Chain Monte Carlo (MCMC) sampling.

## 2. Dataset

The analysis uses the **Pantheon+SH0ES Type Ia Supernova dataset**, consisting of 1701 observations and an associated \(1701\times1701\) covariance matrix.

A redshift cut of

\[
z_{\rm HD}>0.01
\]

is applied, leaving **1590 supernova observations** for the analysis. The corresponding rows and columns are selected from the covariance matrix to preserve the ordering and correlations of the data.

## 3. Cosmological Models

### A. Flat \(\Lambda\)CDM

The dimensionless Hubble parameter is

\[
E(z)=\sqrt{\Omega_m(1+z)^3+(1-\Omega_m)}.
\]

The dimensionless luminosity distance is

\[
\widetilde d_L =
(1+z_{\rm HEL})
\int_0^{z_{\rm HD}}\frac{dz'}{E(z')}.
\]

The theoretical apparent magnitude is

\[
m_{\rm model}
=
5\log_{10}(\widetilde d_L)+\mathcal{M}.
\]

### B. Flat wCDM

The wCDM model allows the dark energy equation-of-state parameter \(w\) to vary.

Its expansion function is

\[
E(z)=
\sqrt{
\Omega_m(1+z)^3+
(1-\Omega_m)(1+z)^{3(1+w)}
}.
\]

The parameter space is now

\[
\theta=(\Omega_m,w,\mathcal{M}).
\]

The \(\Lambda\)CDM model is recovered for \(w=-1\).

## 4. Methodology

### 4.1 Numerical Integration and Distance Modelling

- Implemented luminosity-distance calculations numerically.
- Used `scipy.integrate.cumulative_trapezoid` on a dense redshift grid.
- Applied interpolation to evaluate distances at observed redshifts.
- Validated the numerical implementation against analytical results and Astropy.

### 4.2 Covariance Matrix and Likelihood

The residual vector is

\[
\mathbf r=\mathbf m_{\rm obs}-\mathbf m_{\rm model}.
\]

The correlated chi-squared statistic is

\[
\chi^2=\mathbf r^TC^{-1}\mathbf r,
\]

where \(C\) is the full covariance matrix.

Rather than explicitly calculating its inverse, Cholesky decomposition is used:

\[
C=LL^T.
\]

Solving

\[
L\mathbf y=\mathbf r
\]

gives

\[
\chi^2=\mathbf y^T\mathbf y.
\]

This approach accounts for correlations between supernova observations.

### 4.3 Parameter Estimation and Bayesian Inference

For the \(\Lambda\)CDM model, the analysis includes:

- Maximum-likelihood estimation using Nelder–Mead optimization.
- Two-dimensional posterior grid construction.
- Marginalization over nuisance parameters.
- A custom Metropolis–Hastings sampler.
- Ensemble MCMC sampling using `emcee`.

The wCDM analysis extends the parameter space to three dimensions and includes three-parameter optimization, posterior sampling, convergence diagnostics, and corner plots.

### 4.4 Model Comparison

The two cosmological models are compared using:

- Akaike Information Criterion (AIC).
- Corrected Akaike Information Criterion (AICc).
- Bayesian Information Criterion (BIC).
- Bayes factor.

These provide different ways of assessing whether the additional free parameter in wCDM is justified by the improvement in the fit.

---

## 5. Results and Visualizations

### 5.1 Hubble Diagram

The Hubble diagram compares the observed Pantheon+ supernova apparent magnitudes with theoretical predictions for different matter density parameters.

The residual plot highlights the deviations between the observations and the corresponding cosmological models.

![Pantheon+ Hubble diagram and residuals](Images/hubble_diagram.png)

### 5.2 Flat \(\Lambda\)CDM Constraints

The three approaches — exact posterior grid, Metropolis–Hastings, and `emcee` — give consistent constraints.

| Parameter | Result |
|---|---:|
| \(\Omega_m\) | \(0.332\pm0.018\) |
| \(\mathcal{M}\) | \(23.807\pm0.007\) |
| Minimum \(\chi^2\) | \(1402.92\) |

The posterior distributions and joint parameter constraints are shown below.

![LCDM posterior distributions and corner plot](Images/lcdm_posterior.png)

The results are also consistent with the published matter density constraint of Brout et al. (2022).

### 5.3 MCMC Sampling Diagnostics

The custom Metropolis–Hastings sampler was tested using different proposal step sizes.

| Proposal | Acceptance fraction | Autocorrelation time |
|---|---:|---:|
| Tiny | 0.97 | 1443 |
| Huge | 0.01 | 129 |
| Tuned | 0.34 | 31 |

The comparison illustrates the importance of proposal-step tuning: very small steps produce highly correlated samples, while excessively large steps lead to frequent rejection.

![MCMC sampling diagnostics](Images/mcmc_diagnostics.png)

### 5.4 Flat wCDM Constraints

Allowing \(w\) to vary introduces an additional degree of freedom.

The marginalized posterior constraints are:

| Parameter | Result |
|---|---:|
| \(\Omega_m\) | \(0.295^{+0.064}_{-0.076}\) |
| \(w\) | \(-0.906^{+0.141}_{-0.160}\) |
| \(\mathcal{M}\) | \(23.811\pm0.009\) |

The joint posterior distributions reveal a strong anticorrelation between \(\Omega_m\) and \(w\), with a correlation coefficient of approximately \(-0.94\).

![wCDM three-parameter corner plot](Images/wcdm_corner_plot.png)

### 5.5 Model Comparison

The difference in model-comparison statistics is calculated as wCDM minus \(\Lambda\)CDM.

| Quantity | Difference |
|---|---:|
| \(\Delta\chi^2\) | \(-0.45\) |
| \(\Delta\mathrm{AIC}\) | \(+1.55\) |
| \(\Delta\mathrm{AICc}\) | \(+1.56\) |
| \(\Delta\mathrm{BIC}\) | \(+6.92\) |
| Bayes factor in favour of \(\Lambda\)CDM | Approximately \(6:1\) |

Although wCDM provides a slightly better minimum chi-squared value, the improvement is insufficient to justify the additional parameter under the information criteria considered.

The following plots summarize the residual comparison and the posterior-based model comparison.

![LCDM and wCDM model comparison](Images/model_comparison.png)

---

## 6. Tools and Libraries

The project is implemented in Python using:

| Library | Application |
|---|---|
| NumPy | Numerical computation and array operations |
| Pandas | Data loading and manipulation |
| SciPy | Numerical integration, optimization, and linear algebra |
| Matplotlib | Scientific visualization |
| Astropy | Cosmological validation |
| emcee | Ensemble Markov Chain Monte Carlo sampling |
| corner | Multidimensional posterior visualization |

## 7. Repository Structure

```text
Perihelion---PS-Cosmology/
│
├── Data/
│   ├── Pantheon+SH0ES.dat
│   ├── Pantheon+SH0ES_STAT+SYS.zip
│   └── Readme.md
│
├── Deliverables/
│   ├── Code_Cosmology.ipynb
│   ├── Project_Report.pdf
│   └── Readme.md
│
├── Images/
│   ├── hubble_diagram.png
│   ├── lcdm_posterior.png
│   ├── mcmc_diagnostics.png
│   ├── wcdm_corner_plot.png
│   └── model_comparison.png
│
├── Modules/
│   ├── Perihelion_Cosmology_PS___Module_I.pdf
│   ├── Perihelion_Cosmology_PS___Module_II.pdf
│   ├── Perihelion_Cosmology_PS___Module_III.pdf
│   ├── Perihelion_Cosmology_PS___Module_IV.pdf
│   ├── Perihelion_Cosmology_PS___Resource_Handbook.pdf
│   ├── cosmology.pdf
│   └── Readme.md
│
└── README.md
```

## 8. Running the Project

Clone the repository:

```bash
git clone https://github.com/Shivam3473/Perihelion---PS-Cosmology.git
```

Navigate to the project directory:

```bash
cd Perihelion---PS-Cosmology
```

Install the required libraries:

```bash
pip install numpy pandas scipy matplotlib astropy emcee corner
```

Open the Jupyter notebook:

```bash
jupyter notebook Deliverables/Code_Cosmology.ipynb
```

Ensure that the Pantheon+ data and covariance files are available at the paths expected by the notebook.

## 9. Conclusion

This project presents a computational investigation of dark energy using Type Ia supernova observations.

Starting from numerical luminosity-distance modelling, it develops a parameter-inference pipeline incorporating correlated likelihoods, posterior estimation, MCMC sampling, and cosmological model comparison.

The results favour the simpler \(\Lambda\)CDM model under the information criteria considered. However, this does not establish that \(w\) must be exactly \(-1\). The supernova data alone do not require a departure from the cosmological constant model.

Combining supernova observations with other cosmological probes, particularly Baryon Acoustic Oscillations (BAO) and Cosmic Microwave Background (CMB) measurements, would provide further constraints.

### Limitations

- The published corrected magnitudes and covariance matrix are used as provided.
- Radiation is neglected in the background expansion model.
- The analysis is based on Type Ia supernova observations alone.

## 10. References

1. Brout et al. (2022), *The Pantheon+ Analysis: Cosmological Constraints*. [arXiv:2202.04077](https://arxiv.org/abs/2202.04077).
2. Scolnic et al. (2022). [arXiv:2112.03863](https://arxiv.org/abs/2112.03863).
3. Foreman-Mackey et al. (2013), *emcee: The MCMC Hammer*.

---

**Project:** Perihelion — PS Cosmology  
**Institution:** IIT Kharagpur  
**Author:** Shivam  
**GitHub:** [Shivam3473/Perihelion---PS-Cosmology](https://github.com/Shivam3473/Perihelion---PS-Cosmology)
