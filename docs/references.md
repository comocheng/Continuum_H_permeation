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

## Temperature dependence of Cr₂O₃ permeability (the oxide's $Q_p$)

| Source | Finding |
|---|---|
| Nemanič et al. (2023), Table 3 | Sample 4: $\Phi_{ox}$ = 3.4e-19 mol H₂ m⁻¹ s⁻¹ Pa⁻⁰·⁵, $D_{ox}$ = 9.6e-19 m²/s at 673 K — the anchor |
| Tanaka et al. (2011) | dense Cr₂O₃ scale, 1273 K: 2.1–3.5e-13 mol H₂ m⁻¹ s⁻¹ Pa⁻⁰·⁵; with Nemanič gives $Q_p$ ≈ 160 kJ/mol |
| He et al. (2014), *Fusion Eng. Des.* 89, 35, doi:10.1016/j.fusengdes.2013.11.005 | 366 nm MOCVD Cr₂O₃ on 316L: PRF 117/58/42/24 at 823–973 K; n ≈ 1 → 0.6–0.8 — the 873 K check |
| Stöver et al. (1986) | oxidised Cr, 973–1173 K: apparent $Q_p$ 100–234 kJ/mol depending on oxide damage |
| Kurokawa et al. (2004), *J. Electrochem. Soc.* 151, A1264, doi:10.1149/1.1767349 | growing Cr₂O₃/spinel scale on Fe-16Cr at 1073 K: ~1e-13 mol m⁻¹ s⁻¹ Pa⁻⁰·⁵ (abstract), 3–7× above the 160 kJ/mol fit |
| Buchkremer et al. (1984), *Nucl. Technol.* 66, 550, doi:10.13182/NT84-A33477 | steam-oxidised Incoloy 800: $Q_p$ ≈ 150 kJ/mol, n = 1 (abstract) |
| Luo, Liu & Li (2022), *J. Phys. Chem. C* 126, 9059, doi:10.1021/acs.jpcc.2c02607 | DFT, Cr₂O₃(001): H₂ dissociation barrier 0.79 eV; 2 OH state −0.49 eV/H₂ — scale for Model 2's oxide surface kinetics |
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
