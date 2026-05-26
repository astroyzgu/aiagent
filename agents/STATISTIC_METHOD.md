### galaxy/group properties in the catalog 

There are three kinds of tables, tagged with galaxy, link, or group. The wide-table schema is expected to join galaxies and groups using the link table.

Key Relationships: 

- **Link key:** (`IGAL`, `IGRP`) uniquely identifies a galaxy–group membership, with `RANK` (`PSAT`) as an attribute of that membership.  
- **Pure galaxy fields:** `IGAL`, `RA`, `DEC`, `Z`  
- **Pure group field:**   `IGRP`, `LOGM_GRP`  

Minimally Viable Catalog Schema: Wide Table including **7 essential columns**

| Seq | Column      | Unit/Format    | Data Source(s)     | Description                                        |
|-----|-------------|----------------|--------------------|----------------------------------------------------|
| 1   | `IGAL`      | Integer        | galaxy, link       | Unique galaxy ID; primary key for galaxy-level data |
| 2   | `RA`        | Degree         | galaxy             | Right ascension (J2000)                            |
| 3   | `DEC`       | Degree         | galaxy             | Declination (J2000)                                |
| 4   | `Z`         | dimensionless  | galaxy             | Redshift of the galaxy                             |
| 5   | `RANK`      | Integer        | link               | Rank within the host group (e.g., by luminosity or mass) |
| 6   | `IGRP`      | Integer        | group, link        | Unique host group/cluster ID; group-level key      |
| 7   | `GRP_LOGM`  | log(M☉/h)      | group              | Logarithmic dark‑matter halo mass of the group     |

Possible Supplementary Columns: 

Thanks to the wide-table structure (one row per galaxy), supplementary columns can be added without disrupting the layout. Such columns facilitate more detailed analyses. Below are some example columns spanning galaxy, link, and group sources—though the catalog is not limited to this set.  

| Column      | Unit/Format        | Data Source | Description                                                |
|-------------|--------------------|-------------|------------------------------------------------------------|
| `Z_ERR`     | Integer or code    | galaxy      | Uncertainty of redshifts                                  |
| `Z_SRC`     | Integer or code    | galaxy      | Redshift source flag (e.g., spectroscopic vs. photometric) |
| `MAGAPP`      |             | galaxy      | Apparent magnitdue of the galaxy                                 |
| `MAGABS`      |             | galaxy      | Absolute magnitdue of the galaxy                                 |
| `COLOR_APP`      | log(M☉)            | galaxy      | Rest-frame color drived by Apparent magnitdue         |
| `COLOR_ABS`      | log(M☉)            | galaxy      | Rest-frame color drived by Absolute magnitdue         |
| `LOGM`      | log(M☉)            | galaxy      | Stellar mass of the galaxy                                 |
| `LOGL`      | log(L☉)            | galaxy      | Luminosity of the galaxy                                 |
| `LOGSFR`    | log(M☉/yr)         | galaxy      | Star formation rate (log)                                  |
| `PA`        | Degree             | galaxy      | Position angle of the galaxy                               |
| `Q`         | Dimensionless      | galaxy      | major-minor axis ratio of Morphology                    |
| `VMAX`      | Dimensionless      | galaxy      | vmax of the galaxy                    |
| `RICH`      | Integer            | group       | Group richness (number of members above a threshold)       |
| `GRP_RA`     | dimensionless      | group       | Mean or median ra of the group                       |
| `GRP_DEC`     | dimensionless      | group       | Mean or median dec of the group                       |
| `GRP_Z`     | dimensionless      | group       | Mean or median redshift of the group                       |
| `GRP_LOGL`  | log(L☉)            | group       | Total luminosity of the group (e.g., optical or X‑ray)     |
| `P_SAT`      | [0,1]              | link        | Membership probability (if not binary)                     |
| `DIST_RANK` | Dimensionless      | link        | Projected distance rank within group (alternative to `RANK`)|


### conditional distribution

Calculate distribution of y (histograms) for bins of x. Try to fitting the conditional distribution of y as a function of x. 
P(y|x) = Gaussian
μ(x) = a + bx
σ(x) = c + dx

Gaussian function:

P(y|x) = (1 / (σ(x) * sqrt(2π))) * exp( - (y - μ(x))^2 / (2 * σ(x)^2) )

Substituting μ(x) and σ(x):

P(y|x) = (1 / ((c + d*x) * sqrt(2π))) * exp( - (y - (a + b*x))^2 / (2 * (c + d*x)^2) )

Where:
- a, b: parameters controlling mean μ(x)
- c, d: parameters controlling standard deviation σ(x)
- Constraint: c + d*x > 0 for all x in the observed range

Negative log-likelihood for fitting:

L(a,b,c,d) = Σ_i [ log((c + d*x_i) * sqrt(2π)) + (y_i - (a + b*x_i))^2 / (2 * (c + d*x_i)^2) ]

Possible check of the diagram: 
    - select 5 specific bins to plot the fiber magnitude distribution.
    - Plot the evolution of μ(x) and σ(x). 

### surface brightness

Given total magnitude, half-light radius, and Sérsic index $n$ (standard imaging observables), derive surface brightness under a Sérsic model. This predicts quantities that are often not directly measurable—central surface brightness (blurred by seeing) and mean surface brightness within any circular aperture—relevant for spectroscopic fiber corrections and completeness limits.

Sérsic profile:

$I(r) = I_0 \exp\left[-b_n (r/r_e)^{1/n}\right]$

Enclosed-light fraction within aperture radius $r_{\text{ap}}$:

$f = \mathrm{gammainc}\!\left(2n,\; b_n (r_{\text{ap}}/r_e)^{1/n}\right)$, with $b_n = \mathrm{gammaincinv}(2n, 0.5)$ from $\gamma(2n, b_n)/\Gamma(2n) = 0.5$.

Mean surface brightness in a circular aperture (mag arcsec$^{-2}$):

$\mu_{\text{ap}} = m_{\text{total}} + 2.5\log_{10}(\pi r_{\text{ap}}^2) - 2.5\log_{10}(f)$

Central surface brightness from total magnitude and normalization:

$S_n = \dfrac{n \Gamma(2n) e^{b_n}}{b_n^{2n}}$

$\mu_0 = m_{\text{total}} + 2.5\log_{10}(2\pi r_e^2 S_n) - K_{\text{MAG}}\, b_n$, with $K_{\text{MAG}} = 2.5/\ln(10)$.

Implementation: `scipy.special.gamma`, `gammainc`, `gammaincinv`.

From $(m_{\text{total}}, r_e, n)$ the code yields:
- $\mu_0$ (central; unresolvable in typical seeing)
- $\mu_{\text{ap}}(r)$ for any aperture (fiber throughput, $r_{\text{fib}}$ selection)
- full radial profile once $I_0$ or $\mu_0$ is fixed

DESI example (Dey et al. 2021 reference galaxy: $m_{\text{total}}=23.4$, $r_e=0.45''$, $n=1$):
- $\mu_0 = 22.54$ mag arcsec$^{-2}$
- $\mu_{\text{ap}}(r_e) = 23.66$ mag arcsec$^{-2}$ (mean within half-light radius)
- $\mu_{\text{ap}}(0.75'') = 24.30$ mag arcsec$^{-2}$ (mean within DESI fiber radius; diameter $1.5''$)

### Galaxy Stellar Mass Function 
It is defined by the number density of galaxies per unit stellar mass interval. 

Volume definition: The comoving volume V is determined by the redshift range [z_min, z_max] and sky area Ω (in square degree) over which the galaxy sample is considered:
    V = Ω/41253 × ∫_{z_min}^{z_max} (dV/dz) dz = Ω/41253deg × ∫_{z_min}^{z_max} [d_C^2(z) / H(z)] dz
where d_C(z) is the comoving distance, H(z) is the Hubble parameter, and Ω is the survey solid angle in steradians (e.g., Ω = 4π for full sky, or ~π/2 for half-sky surveys like SDSS). Different redshift ranges and sky areas yield different total volumes and thus different number density normalizations. Surveys often adopt a maximum redshift z_max that balances volume coverage against sample completeness. 