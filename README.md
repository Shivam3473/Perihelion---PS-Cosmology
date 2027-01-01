# Perihelion — PS Cosmology

### Measuring Dark Energy with Type Ia Supernovae: Bayesian Parameter Inference from Pantheon+

This project investigates the expansion history of the Universe and the nature of dark energy using the **Pantheon+ Type Ia Supernova dataset**.

The primary objective is to constrain cosmological parameters through numerical modelling, statistical inference, and Bayesian analysis. Two cosmological models are investigated: **Lambda Cold Dark Matter ($\Lambda\mathrm{CDM}$)** and **wCDM**, an extension in which the dark energy equation-of-state parameter is allowed to vary.

---

## 1. Project Overview

Type Ia supernovae act as standardizable candles in observational cosmology. Their observed apparent magnitudes, together with their redshifts, provide information about luminosity distances and the expansion history of the Universe.

This project aims to constrain the following cosmological parameters:

- Matter density parameter, $\Omega_m$.
- Nuisance parameter, $\mathcal{M}$.
- Dark energy equation-of-state parameter, $w$.

The analysis progresses from the standard flat $\Lambda\mathrm{CDM}$ model to flat wCDM, using likelihood-based optimization, posterior estimation, and Markov Chain Monte Carlo (MCMC) sampling.

## 2. Dataset

The analysis uses the **Pantheon+SH0ES Type Ia Supernova dataset**, consisting of 1701 observations and an associated $1701 \times 1701$ covariance matrix.

A redshift cut of

$$z_{\mathrm{HD}} > 0.01$$

is applied, leaving **1590 supernova observations** for the analysis.

The corresponding rows and columns are selected from the covariance matrix to preserve the ordering and correlations of the observations.

## 3. Cosmological Models

### 3.1 Flat $\Lambda\mathrm{CDM}$

The dimensionless Hubble parameter is

$$E(z) = \sqrt{\Omega_m(1+z)^3 + (1-\Omega_m)}.$$

The dimensionless luminosity distance is

$$\widetilde{d}_L = (1 + z_{\mathrm{HEL}}) \int_0^{z_{\mathrm{HD}}} \frac{dz'}{E(z')}.$$

The theoretical apparent magnitude is modelled as

$$m_{\mathrm{model}} = 5\log_{10}(\widetilde{d}_L) + \mathcal{M}.$$

The free parameters are

$$\theta = (\Omega_m, \mathcal{M}).$$

### 3.2 Flat wCDM

The wCDM model generalizes $\Lambda\mathrm{CDM}$ by allowing the dark energy equation-of-state parameter $w$ to vary.

Its expansion function is

$$E(z) = \sqrt{\Omega_m(1+z)^3 + (1-\Omega_m)(1+z)^{3(1+w)}}.$$

The parameter space is now

$$\theta = (\Omega_m, w, \mathcal{M}).$$

The $\Lambda\mathrm{CDM}$ model is recovered when

$$w = -1.$$

---

## 4. Methodology

### 4.1 Numerical Integration and Distance Modelling

The luminosity-distance integral is evaluated numerically.

The implementation involves:

- Constructing a dense redshift grid.
- Using `scipy.integrate.cumulative_trapezoid` to calculate the cumulative integral.
- Applying interpolation to evaluate distances at the observed redshifts.
- Validating the numerical implementation against analytical results and Astropy.

This approach provides an efficient way to evaluate luminosity distances repeatedly during parameter estimation.

### 4.2 Covariance Matrix and Likelihood

The residual vector is defined as

$$\mathbf{r} = \mathbf{m}_{\mathrm{obs}} - \mathbf{m}_{\mathrm{model}}.$$

The correlated chi-squared statistic is

$$\chi^2 = \mathbf{r}^T C^{-1} \mathbf{r},$$

where $C$ is the full covariance matrix.

Rather than explicitly calculating the inverse of the covariance matrix, Cholesky decomposition is used:

$$C = L L^T.$$

Solving

$$L\mathbf{y} = \mathbf{r}$$

allows the chi-squared statistic to be evaluated as

$$\chi^2 = \mathbf{y}^T \mathbf{y}.$$

This method accounts for correlations between supernova observations while avoiding explicit matrix inversion.

### 4.3 Parameter Estimation and Bayesian Inference

For the $\Lambda\mathrm{CDM}$ model, the analysis includes:

- Maximum-likelihood estimation using Nelder–Mead optimization.
- Construction of two-dimensional posterior grids.
- Marginalization over nuisance parameters.
- Implementation of a custom Metropolis–Hastings sampler.
- Ensemble MCMC sampling using `emcee`.

The wCDM analysis extends the parameter space to three dimensions and includes:

- Three-parameter maximum-likelihood optimization.
- Three-dimensional ensemble MCMC sampling.
- Posterior distributions and parameter correlations.
- Autocorrelation and convergence diagnostics.
- Corner plots for visualizing multidimensional posterior distributions.

### 4.4 Model Comparison

The $\Lambda\mathrm{CDM}$ and wCDM models are compared using:

- Akaike Information Criterion (AIC).
- Corrected Akaike Information Criterion (AICc).
- Bayesian Information Criterion (BIC).
- Bayes factor.

These criteria help assess whether the improvement in the fit justifies introducing an additional free parameter.

---

## 5. Results and Visualizations

### 5.1 Hubble Diagram

The Hubble diagram compares the observed Pantheon+ supernova apparent magnitudes with theoretical predictions for different matter density parameters.

The residual plot highlights the deviations between observations and the corresponding cosmological models.

![Pantheon+ Hubble diagram and residuals](Images/hubble_diagram.png.png)

### 5.2 Flat $\Lambda\mathrm{CDM}$ Constraints

The exact posterior grid, Metropolis–Hastings sampler, and `emcee` ensemble sampler provide consistent constraints on the cosmological parameters.

The approximate results are:

| Parameter | Result |
|---|---:|
| Matter density, $`\Omega_m`$ | $`0.332 \pm 0.018`$ |
| Nuisance parameter, $`\mathcal{M}`$ | $`23.807 \pm 0.007`$ |
| Minimum $`\chi^2`$ | $`1402.92`$ |

The marginalized posterior distributions and joint parameter constraints are shown below.

![LCDM posterior distributions and corner plot](Images/lcdm_posterior.png)

### 5.3 MCMC Sampling Diagnostics

The custom Metropolis–Hastings sampler is tested using different proposal step sizes.

The comparison illustrates the importance of tuning the proposal distribution:

- Very small proposal steps lead to high acceptance rates but slow exploration of parameter space.
- Excessively large proposal steps lead to frequent rejection.
- Properly tuned proposal steps provide a better balance between acceptance and exploration.

The sampling behaviour and walker traces are illustrated below.

![MCMC sampling diagnostics](Images/mcmc_diagnostics.png)

### 5.4 Flat wCDM Constraints

Allowing $w$ to vary introduces an additional degree of freedom.

The approximate marginalized posterior constraints are:

| Parameter | Result |
|---|---:|
| Matter density, $`\Omega_m`$ | $`0.295^{+0.064}_{-0.076}`$ |
| Equation-of-state parameter, $`w`$ | $`-0.906^{+0.141}_{-0.160}`$ |
| Nuisance parameter, $`\mathcal{M}`$ | $`23.811 \pm 0.009`$ |

The joint posterior distributions reveal correlations between the cosmological parameters, particularly between $\Omega_m$ and $w$.

The three-dimensional corner plot is shown below.

![wCDM three-parameter corner plot](Images/wcdm_corner_plot.png)

### 5.5 Model Comparison

The differences in model-comparison statistics are calculated as wCDM minus $\Lambda\mathrm{CDM}$.

| Quantity | Difference |
|---|---:|
| $`\Delta\chi^2`$ | $`-0.45`$ |
| $`\Delta\mathrm{AIC}`$ | $`+1.55`$ |
| $`\Delta\mathrm{AICc}`$ | $`+1.56`$ |
| $`\Delta\mathrm{BIC}`$ | $`+6.92`$ |

The Bayes factor also favours $\Lambda\mathrm{CDM}$, with an approximate preference of $6:1$.

Although wCDM provides a slightly lower minimum chi-squared value, the improvement is insufficient to justify the additional parameter under the information criteria considered.

The following plots summarize the residual comparison and posterior distributions of the two models.

![LCDM and wCDM model comparison](Images/model_comparison.png)

---

## 6. Tools and Libraries

The project is implemented in Python using the following libraries:

| Library | Application |
|---|---|
| NumPy | Numerical computations and array operations |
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
│   ├── hubble_diagram.png.png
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

### Clone the repository

```bash
git clone [https://github.com/Shivam3473/Perihelion---PS-Cosmology.git](https://github.com/Shivam3473/Perihelion---PS-Cosmology.git)
```

### Navigate to the project directory

```bash
cd Perihelion---PS-Cosmology
```

### Install the required libraries

```bash
pip install numpy pandas scipy matplotlib astropy emcee corner
```

### Open the Jupyter notebook

```bash
jupyter notebook Deliverables/Code_Cosmology.ipynb
```

Ensure that the Pantheon+ data and covariance files are available at the paths expected by the notebook.

---

## 9. Conclusion

This project presents a computational investigation of dark energy using Type Ia supernova observations.

Starting from numerical luminosity-distance modelling, it develops a parameter-inference pipeline incorporating correlated likelihoods, posterior estimation, MCMC sampling, and cosmological model comparison.

The results favour the simpler $\Lambda\mathrm{CDM}$ description under the information criteria considered. However, this does not establish that the dark energy equation-of-state parameter must be exactly $w=-1$. Rather, the supernova analysis does not provide sufficient statistical motivation for introducing an additional free parameter.

Combining supernova observations with other cosmological probes, particularly Baryon Acoustic Oscillations (BAO) and Cosmic Microwave Background (CMB) measurements, would provide further constraints on the expansion history of the Universe.

### Limitations

- The analysis uses the published corrected magnitudes and covariance matrix.
- Radiation is neglected in the background expansion model.
- The analysis is based on Type Ia supernova observations alone.
- The wCDM model assumes a constant dark energy equation-of-state parameter.

---

## 10. References

1. Brout et al. (2022), *The Pantheon+ Analysis: Cosmological Constraints*. [arXiv:2202.04077](https://arxiv.org/abs/2202.04077).
2. Scolnic et al. (2022), *The Pantheon+ Analysis: The Full Data Set and Light-Curve Release*. [arXiv:2112.03863](https://arxiv.org/abs/2112.03863).
3. Foreman-Mackey et al. (2013), *emcee: The MCMC Hammer*.

---

**Project:** Perihelion — PS Cosmology: Measuring Dark Energy with Type Ia Supernovae: Bayesian Parameter Inference from Pantheon+  
**Institution:** IIT Kharagpur  
**Author:** Shivam Tibrewal  
**Mail:** tibrewalshivam05@gmail.com  
**GitHub:** [Shivam3473/Perihelion---PS-Cosmology](https://github.com/Shivam3473/Perihelion---PS-Cosmology)
