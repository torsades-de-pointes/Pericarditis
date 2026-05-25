# Respirophasic Echo Variation
### Constrictive Pericarditis · Restrictive Cardiomyopathy · Normal Physiology

**→ [Open the Interactive App](https://torsades-de-pointes.github.io/Pericarditis/)**

---

A self-contained, browser-based educational tool for cardiology fellows preparing for echo boards. Built from primary literature — Garcia 2016, Geske 2016, and the 2025 ACC Expert Consensus Statement on Pericarditis (Wang, Klein et al., JACC 2025).

No installation. No login. Works offline after first load.

---

## What's Inside

| Section | Content |
|---|---|
| **Physiology** | Dual mechanism in CP (pressure dissociation + IV dependence); flow diagrams for all 3 conditions; cardiac diagram SVG |
| **Parameters** | 3-tab interface (Normal / CP / RCMP) — MV, TV, HV, PV Doppler + pressures + TDI, each with animated waveforms |
| **2025 Algorithm** | ACC diagnostic flowchart (Fig 12, Wang 2025) — medial e' cutoffs, annulus reversus, HV reversal; full Mayo Criteria Sn/Sp/PPV/NPV |
| **Hemodynamics** | Catheterization findings — square root sign, SAI >1.1, discordant vs concordant pressure changes, pressure tracing SVGs |
| **Comparison Table** | 22 parameters side-by-side across Normal / CP / RCMP |
| **TDI / e'** | Annulus paradoxus, annulus reversus, E/e' paradox in CP; animated e' waveforms |
| **Board Quiz** | 15 questions, Klein/EchoSAP style, with full explanations |
| **References** | 12 primary sources with DOIs |

---

## Key Features

- **Animated Doppler waveforms** — canvas-based, real-time sine-wave respiratory cycle. Toggle on/off.
  - CP: MV E ↓ >25% insp · TV E ↑ >40% insp · HV expiratory diastolic reversal
  - RCMP: No variation · HV inspiratory reversal · Low e'
  - Normal: Physiological variation only
- **Morning / Dark theme toggle** — warm champagne palette or dark mode
- **Sticky side navigation** with section scrollspy
- **Fully offline-capable** — single `.html` file, no external dependencies except Google Fonts

---

## Clinical Reference Card

| Parameter | Normal | **CP** | RCMP |
|---|---|---|---|
| MV E variation | <10% | **↓ >25% insp** | <10% |
| TV E variation | ~10–15% | **↑ >40% insp** | <10% |
| HV diastolic reversal | Absent | **Expiratory** | Inspiratory |
| Medial e' | >8 cm/s | **Preserved >8 (annulus paradoxus)** | <7 cm/s |
| E/e' | <8 | <15 (falsely low) | >15 |
| Annulus reversus | No | **Medial ≥ Lateral** | No |
| LVEDP vs RVEDP | LVEDP > RVEDP | **≈ Equal (≤5 mmHg)** | LVEDP >> RVEDP |
| SAI (cath) | ~1.0 | **>1.1 (Sn 97%, Sp 100%)** | ≤1.1 |
| Septal bounce | No | **Yes** | No |

---

## Sources

1. Geske JB et al. *Differentiation of Constriction and Restriction.* JACC. 2016;68(21):2329–47.
2. Wang TKM, Klein AL et al. *2025 ACC Expert Consensus Statement on Pericarditis.* JACC. 2025;86(25):2691–2719.
3. Garcia MJ. *Constrictive Pericarditis Versus Restrictive Cardiomyopathy?* JACC. 2016;67(17):2061–76.
4. Welch TD et al. *Mayo Clinic Echocardiographic Criteria for CP.* Circ Cardiovasc Imaging. 2014.
5. Talreja DR et al. *Systolic area index >1.1.* JACC. 2008;51(3):315–9.
6. Asher CR, Klein AL. *Clinical Echocardiography Review, 2nd Ed.* Wolters Kluwer, 2015.

---

## Related Tools

- **[CardioMEchanics](https://torsades-de-pointes.github.io/CardioMEchanics/)** — Pressure-volume loop simulator

---

*UAB Cardiovascular Disease Fellowship · Echo Boards 2026*
*Vibhu Parcha, MD · [torsades-de-pointes](https://github.com/torsades-de-pointes)*
