# The two-sided wall

```{note}
**Both models.** The two-sided wall is built for Model 1 (Henry oxide, Levels 1–5) and
for Model 2 (surface kinetics, the L6 family). The fork described in {doc}`two-models`
applies unchanged: do not compare a Model 1 number with a Model 2 number.
```

## Purpose

Levels 1–6 put an oxide on the upstream face only. The downstream metal surface is held
at $K_s\sqrt{P_{dn}}$, which in Model 2 means instant recombination. A real component,
though, can oxidise on both faces, the two oxides can differ, and the gases on the two
sides can differ. The two-sided wall is

$$\text{gas}_{up}\;|\;\text{face}_{up}\;|\;\text{metal}\;|\;\text{face}_{dn}\;|\;\text{gas}_{dn}$$

Each face is described independently: oxide or none, its thickness, its defects
(pinholes, cracks, oxide grain boundaries), its surface kinetics, and the co-adsorbing
gases that occupy its surface sites.

**What it cannot tell you.** The model has no constriction (spreading) resistance around
a defect, so it gives two bounds rather than one answer whenever there are defects (see
below). Reactive gases are also outside it: water that oxidises the metal and releases
H, or an oxide that grows with $p_{O_2}$.

## At a glance

| | |
|---|---|
| **Inputs** | per face: oxide $(D_{ox}, K_{ox}, L_{ox})$ or none, defect fractions, $k_{diss}$, $K_{eq}$ (Model 2), co-adsorbate $K_X$; per side: $P_{H_2}$, co-adsorbate partial pressures; the metal $(D, K_s, L_m)$ |
| **Outputs** | `flux`, `X` (degree of rate control of each step), `regime`, `frac_defect_up`/`_dn`, `columns`; `solve_mixed` gives the upper bound |
| **Code** | [`two_sided`](../api/two_sided), wrapper `two_sided_model_wrapper` in [`sensitivity`](../api/sensitivity) |
| **Solver** | closed-form inverse per face + one bracketed `brentq` on J per column |
| **Notebooks** | `effect-of-downstream-oxide.ipynb`, `sensitivity_regime_two_sided.ipynb` in each study |

## One 1-D stack

Let $s$ be the $\sqrt{P}$-equivalent of the H concentration in the metal at a face,
$C = K_s s$, the variable the Level 6 code already uses. A column of wall carries one
flux $J$ through three steps:

$$
J = j_{up}(s_1),\qquad J = \beta\,(s_1 - s_2),\qquad J = -\,j_{dn}(s_2),
\qquad \beta = \frac{D_{eff}K_s}{L_m}
$$

$j(s)$ is the flux **into** the metal from that face's own gas. One function therefore
serves both faces, and the minus sign turns uptake into release. Reciprocity (swap the
gases and the faces, and $J$ changes sign) holds by construction and is tested.

Every face function used here has a closed-form inverse $s(J)$, so the residual
$\beta\,(s_1(J) - s_2(J)) - J$ is a function of $J$ alone. It decreases strictly, and it
is bracketed by $J = 0$ and the bare-metal flux $\beta(\sqrt{P_{up}} - \sqrt{P_{dn}})$.

### Face functions

| path | Model 1 | Model 2 |
|---|---|---|
| intact oxide | $j = A(P - s^2)$, $A = D_{ox}K_{ox}/L_{ox}$ | surface in series with $j = \alpha(g(\theta) - s)$ |
| crack | $A \to A/\gamma$ | $\alpha \to \alpha/\gamma$ |
| oxide grain boundary | $A \to \psi A$ | $\alpha \to \psi\alpha$ |
| pinhole, or no oxide | $s = \sqrt{P}$ | metal surface kinetics, $g(\theta) = s$ |

In Model 2 the coverage is carried as $t = \theta/(1-\theta)$, which keeps full
precision near $\theta \to 1$, where slow recombination puts the downstream face. With
$a = k_{diss}P/B^2$ and $c = k_{diss}/K_{eq}$:

$$
J_{surf} = \frac{a - c\,t^2}{(1+t)^2},\qquad g = \frac{B\,t}{\sqrt{K_{eq}}}
$$

For a given $J$, $t$ is the positive root of a quadratic, which gives the closed-form
inverse. With $B = 1$ these are exactly the Level 6 expressions
(`surface_flux`, `g_theta`).

**Downstream recombination.** The downstream face uses the same equations with
$P = P_{dn}$. At $P_{dn} = 0$ recombination is finite, so $s_2 > 0$. This differs from
L5L6, which fixes $s_2 = \sqrt{P_{dn}}$. Passing `kinetics=None` (or
`downstream_recombination='instant'` to the wrapper) restores the L5L6 boundary, which
is how the limit test reproduces L5L6.

## Two faces of defects: two bounds

Defects on the two faces need not line up, so the wall is no longer a set of independent
1-D paths. How much hydrogen moves *sideways* in the metal, from under an upstream
pinhole to a downstream one, decides the flux, and a 1-D model cannot compute that.
Two limits bracket it.

**Columns: the lower bound and the primary result.** There is no sideways diffusion.
Each pairing of an upstream path $u$ with a downstream path $d$ is a column, solved as a
1-D stack:

$$J = \sum_u\sum_d w_{ud}\,J_{stack}(u, d)$$

With the defects on the two faces placed independently, $w_{ud} = f_{u,up}f_{d,dn}$.
The `overlap` option changes only the pinhole/pinhole area: `'never'` gives
$\max(0, f_{up} + f_{dn} - 1)$ and `'aligned'` gives $\min(f_{up}, f_{dn})$. The other
cells are refilled so that each face keeps its own fractions. With no downstream oxide,
this is exactly the Level 3/5 parallel-path model, and the test suite checks it against
`calculate_parallel_path_flux` and `calculate_full_model_flux_L346_v2`.

**Mixed: the upper bound.** Sideways diffusion is infinitely fast, so each face presents
one $s$ and its paths act in parallel:

$$J_{face}(s) = \sum_k f_k\,j_k(s)$$

In Model 1 any pinhole then fixes its face at $\sqrt{P_{gas}}$ and the oxide on that face
stops mattering. That is the correct *limit*, not a best estimate: a real pinhole has a
spreading resistance (a disc of radius $r$ feeding a half-space conducts $4rD$), which
the limit sets to zero. In Model 2 the metal's surface kinetics keep every pinhole finite.

Adding sideways conductance can only raise the flux, so

$$J_{columns} \le J_{true} \le J_{mixed}$$

which the test suite checks on random walls. The wrapper reports
`spread_ratio` $= J_{mixed}/J_{columns}$. Where it is near 1, the defect geometry does not
matter. Where it is large, the answer depends on how big the defects are and how they are
spaced, and the next step would be a spreading-resistance model with a pinhole radius.

## Other gases: site blocking

A co-adsorbing species X (H₂O, CO, …) in fast adsorption equilibrium competes with H for
surface sites (competitive Langmuir):

$$\theta_v = \frac{1-\theta_H}{B},\qquad B = 1 + \sum_X K_X(T)\,P_X$$

Replacing $(1-\theta)$ by $\theta_v$ slows dissociation by $B^2$ and leaves recombination
unchanged. The coverage that is in equilibrium with a given $P_{H_2}$ rises by the factor
$B$, so the subsurface concentration does not change:

$$J = 0 \;\Rightarrow\; g = \sqrt{P}\quad\text{whatever } B \text{ is}$$

**Blocking changes the kinetics, never the equilibrium solubility. It can therefore
change the flux only where a surface step limits it.** This is the single most useful
statement for the question "do other gases matter?", and it is tested both ways: no
effect on a fast surface, a monotone fall on a slow one.

Model 1 has no surface step, so other gases act in it only through $P_{H_2}$. That is a
limitation of Model 1, not a finding about the gases.

$K_X(T) = K_{X,ref}\exp[-H_X/R\,(1/T - 1/T_{ref})]$ comes from `COADSORBATES` in
`study_config.py`. The shipped values are **placeholders**.

## Degrees of rate control

Each step's differential resistance on the common $s$ scale is

$$
r_{face} = -\frac{ds}{dJ},\qquad r_{metal} = \frac{1}{\beta}
$$

$r_{face}$ splits into an oxide part ($1/\alpha$, or $1/(2As)$ in Model 1) and a surface
part, $(B/\sqrt{K_{eq}})(1+t)^3/(2(a + ct))$, which is the Level 6 `surface_resistance`
with blocking. The degree of rate control is $X_i = r_i/\sum r$. This equals
$\partial\ln J/\partial\ln k_i$, because each step's flux is proportional to its own rate
constant, so the $X_i$ sum to 1. On the columns wall it is the flux-weighted mean over the
columns, $X_i = \sum_c (w_cJ_c/J)X_{i,c}$, which still sums to 1. The test suite checks
it against finite differences.

The regime is the argmax over the five steps `surface_up`, `oxide_up`, `metal`,
`oxide_dn` and `surface_dn`. Defect bypass is not a regime: in the columns picture a
bypassed face hands its share to the other steps. The bypass is reported separately as
`frac_defect_up` and `frac_defect_dn`.

## What the shipped studies show (at their operating points)

These come from `effect-of-downstream-oxide.ipynb`, Section 8, and depend on placeholder
data, so read them as what the model does, not as predictions.

- **Model 1.** All three walls are metal-limited at 873 K and 1 bar, so a second 1 µm oxide
  lowers the flux by only 8–20 %. Moving a fixed amount of oxide from the upstream face to
  the downstream face matters most at intermediate pressures (about 30 % at 1 Pa for 316L).
  This is because a Henry layer's resistance depends on the pressure it sees.
- **Model 2, 316L (Guo).** With finite recombination, the bare downstream 316L surface
  limits the Levels 1–6 wall (`surface_dn` ≈ 0.99): the flux is 15× below the L5L6
  value. A downstream Cr₂O₃ layer *raises* the flux, because its recombination (with the
  placeholder oxide $K_{eq}$) is much faster than the metal's. The result hangs on two
  surface parameters that nobody has measured, which is reason to measure them.
- **Model 2, Hastelloy N and Incoloy 802.** A second oxide roughly halves the flux, and the
  columns/mixed band is wide (4–7×) when the oxides have pinholes. Defect geometry matters
  for these walls.

### What the two-sided sensitivity analysis shows

`sensitivity_regime_two_sided.ipynb` (Model 2, isothermal at 873 K, 34 sampled
parameters, about 3,500 rows per regime cluster) gives the same picture in all three
studies:

- Inside the `oxide_dn` and `surface_dn` clusters, a downstream parameter is the top
  driver of log flux: `oxide_thickness_dn` at 3.3–3.8× the dummy-parameter noise floor,
  and `k_diss_ref_dn` at 4.6–5.3×. Once a downstream step limits the wall, that step's
  own properties set the flux, as they would for an upstream step.
- In the untargeted `metal` preset, downstream parameters only just clear the noise floor
  (at most 1.2×). Over the default ranges, the downstream face matters only when a
  downstream step becomes the slow one.
- Water partial pressure is at or below the noise floor everywhere except the
  surface-limited clusters, and even there it reaches only 1.0–1.2×, with placeholder
  adsorption constants. This is what the site-blocking argument above predicts.
