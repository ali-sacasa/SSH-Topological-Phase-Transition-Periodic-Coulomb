# Topological Phase Transition in the SSH Model under a Periodic Coulomb Correction

**Sebastián Alí Sacasa Céspedes** — Universidad de Costa Rica

The Su–Schrieffer–Heeger (SSH) chain is the simplest example of a topological phase. Its phase is labelled by an integer invariant, the winding number of the Bloch Hamiltonian, and is detected at the boundary by zero-energy edge states (bulk–boundary correspondence).

This notebook asks how that picture changes once the hoppings are dressed by a long-range interaction: a Coulomb potential made periodic by Ewald summation.

📓 [`ssh_topological_transition_periodic_coulomb.ipynb`](ssh_topological_transition_periodic_coulomb.ipynb)

---

## Mathematical setting

**Bloch Hamiltonian.** With intra-cell hopping $v$ and inter-cell hopping $w$,

$$
H(k) = \begin{pmatrix} 0 & h(k) \\ \overline{h(k)} & 0 \end{pmatrix},
\qquad h(k) = v + w e^{-ik}, \qquad k \in S^1 .
$$

Chiral symmetry confines $h(k)$ to a loop in $\mathbb{C}\setminus\lbrace 0\rbrace$ whenever the gap is open. The winding number

$$
\nu = \frac{1}{2\pi i}\oint_{S^1} \frac{d}{dk}\log h(k) dk \in \mathbb{Z}
$$

is a homotopy invariant, an element of $\pi_1(\mathbb{C}^\times) \cong \mathbb{Z}$. It can change only when the gap closes, at $v = w$.

**Invariants computed numerically:**
- the winding number $\nu$;
- the Berry phase and the Zak phase of the lower band (quantised to $\lbrace 0, \pi\rbrace \bmod 2\pi$);
- edge-state counting and localisation on finite open chains, as the boundary signature of $\nu$.

**Periodic Coulomb potential.** The bare $1/r$ sum is only conditionally convergent. Ewald splitting turns it into two rapidly convergent sums:

$$
\frac{1}{r} = \underbrace{\frac{\operatorname{erfc}(\alpha r)}{r}}_{\text{real space}} + \underbrace{\frac{\operatorname{erf}(\alpha r)}{r}}_{\text{reciprocal space}}
$$

together with a self-energy correction. A screened two-term potential, $V(r) = \tfrac{e^2}{4\pi r}\big(e^{-\mu r} - 1\big)$, then renormalises the hoppings, $v \mapsto v + \delta v$ and $w \mapsto w + \delta w$.

## Results

| Regime | $\nu$ | Gap | Edge states |
|---|---|---|---|
| $v < w$ (topological) | $\pm 1$ | open | 2 |
| $v = w$ (critical) | — | closed | 0 |
| $v > w$ (trivial) | 0 | open | 0 |

With the Coulomb correction, the effective ratio $v_{\mathrm{eff}}/w_{\mathrm{eff}}$ falls below the bare $v/w$. The topological region therefore extends to larger bare $v$: the edge states survive up to $v \approx 0.90$, against $v \approx 0.825$ without the correction, at $w = 1$ on a 20-cell chain. Long-range interactions move the transition but leave the invariant intact.

## Running

```bash
pip install numpy scipy matplotlib tqdm jupyter
jupyter notebook ssh_topological_transition_periodic_coulomb.ipynb
```

---

## License and citation

© 2026 Sebastián Alí Sacasa Céspedes. **Free for research, teaching and personal use. Commercial use requires a licence.**

| What | Licence |
|---|---|
| Source code | [PolyForm Noncommercial 1.0.0](LICENSE) |
| README and the text and figures of the notebook | [CC BY-NC-ND 4.0](LICENSE-DOCS) |

You may read, run, share and cite this work for any non-commercial purpose, with attribution. Any commercial use needs a separate licence from the author(s), including use inside a company product or service, paid consulting, or redistribution of the written material. See [COMMERCIAL.md](COMMERCIAL.md); enquiries to sebastian.sacasa@ucr.ac.cr.

To cite it, use GitHub's **"Cite this repository"** button, which reads [`CITATION.cff`](CITATION.cff).
