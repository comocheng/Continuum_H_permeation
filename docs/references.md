# References

## Foundational theory

| Source | Used for |
|---|---|
| Sieverts (1929) | Square-root pressure dependence of dissolved hydrogen |
| Richardson & Antill (1955) | Permeation through metals |
| Langmuir (1918) | Surface adsorption isotherm |
| Oriani (1970) | Local-equilibrium trapping; why trapping leaves steady flux unchanged — {doc}`STEADY_STATE` |
| McNabb & Foster (1963) | Kinetic trapping; the same steady-state result — {doc}`STEADY_STATE` |
| Strehlow & Savage (1974) | Parallel-path transport through defective coatings — {doc}`theory/level3-defective-oxide` |
| Hart (1957), Underwood (1970) | Grain-boundary diffusion and stereology |
| Palumbo & Aust (1990) | Grain-boundary structure dependence |

## Material property sources

| Source | Supplies |
|---|---|
| Guo et al. (2025) | 316L diffusivity, solubility, permeability — the active study |
| Fuerst et al. (2024) | Hastelloy N permeation data |
| Schmidt et al. (1985) | Incoloy 802 (X40 NiCrAlTi 31/19) diffusivity and solubility |
| Nemanič et al. (2023), *IJHE* 48, 9723, doi:10.1016/j.ijhydene.2022.11.267 | Cr₂O₃ transport properties (Sieverts form) |
| Stöver et al. (1986) | Cr₂O₃ activation energies |
| Grant et al. (1988) | Surface dissociation rate constants |
| Chen, Yu & Zheng (2010), *Sci. China Tech. Sci.* 53, 88, doi:10.1007/s11431-010-4112-3 | DFT: interstitial atomic H in Cr₂O₃; $E_D$ = 0.73 eV (70.3 kJ/mol) |

## Species of hydrogen in Cr₂O₃ (the `K_ox` calibration, {doc}`caveats`)

| Source | Finding |
|---|---|
| Stöver, Buchkremer & Hecker (1986), *Surf. Coat. Technol.* 28, 281, doi:10.1016/0257-8972(86)90085-X | permeation through chromia-scaled Cr; "the transport mechanism seems to be of an atomic nature" |
| Tanaka, Ueda, Kawamura & Maruyama (2011), *ISIJ Int.* 51, 638, doi:10.2355/isijinternational.51.638 | flux through dense Cr₂O₃ ∝ $\sqrt{p_{H_2}}$, i.e. Sieverts |
| Connétable, Young & Zhang (2025), *J. Phys. Chem. C*, doi:10.1021/acs.jpcc.5c02977 | DFT: H as H⁰/H⁺/H⁻; molecular H₂ negligible |
| Strehlow & Savage (1974), *Nucl. Technol.* 22, 127, doi:10.13182/NT74-A16282 | oxidised metals: exponent above ½, attributed to defects |
| Humrickhouse et al. (2012), INL/EXT-11-23265 | Incoloy 800H: exponent 0.85–1.05, read as surface-limited |
| Zhu et al. (2021) | Grain size from EBSD |

## Sensitivity analysis methodology

| Source | Used for |
|---|---|
| Pianosi & Wagener (2018) | PAWN index, and the dummy-parameter significance test |
| Borgonovo (2007) | The δ moment-independent importance measure |
| Puy, Lo Piano & Saltelli (2020) | Documented failure modes of PAWN — see {doc}`caveats` |

## Where the numbers actually live

Material values are not stored in this documentation. They live in each study's
own `study_config.py`, every entry carrying a `reference` field naming its source:

- [`Guo_etal_2025/study_config.py`](https://github.com/Azeezakinyemi999/Continuum_H_permeation/blob/main/Guo_etal_2025/study_config.py)
- [`Fuerst_et_al_2024/study_config.py`](https://github.com/Azeezakinyemi999/Continuum_H_permeation/blob/main/Fuerst_et_al_2024/study_config.py)
- [`incoloy802_cr2o3/study_config.py`](https://github.com/Azeezakinyemi999/Continuum_H_permeation/blob/main/incoloy802_cr2o3/study_config.py)

The full bibliography in BibTeX form, 32 entries, is
[`latex/references.bib`](https://github.com/Azeezakinyemi999/Continuum_H_permeation/blob/main/latex/references.bib).
