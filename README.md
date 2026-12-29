# A Formal Taxonomy of Physical Resonance Mechanisms

Publication ID: `c4e7a85b-1459-4ea5-856a-43aa9e4e8e49`
DOI: https://doi.org/10.5281/zenodo.20563391
Archive: https://github.com/oldrich-research/resonance-taxonomy

## Repository status

This is the canonical public archive and release surface for the Zenodo DOI above.

The older repository `oldrich-research/formal-resonance-taxonomy` is a legacy source-package mirror created during the pre-Zenodo transport phase. It contains the RevTeX/PDF/arXiv-style source bundle, but this repository is the DOI-bearing canonical release.

## Post-publication status note, 2026-06-24

Follow-up work on latent-state observability / DATA-01 source-access semantics did not change the bounded taxonomy claim in this manuscript. It narrowed the downstream empirical-source route: no current local DATA-01 or source-family packet satisfies the later admissibility stack for empirical detector-source promotion.

The paper should therefore be read as a bounded taxonomy/methods result over the audited 54-case corpus, not as evidence for a new universal resonance mechanism and not as an empirical detector-data claim.

## Correction, December 2026

Sections 6 and 7 of the manuscript below name a table of the 54 cases and its checksum. That file is not in the Zenodo record. A public table with 54 rows is in the [older repository](https://github.com/oldrich-research/formal-resonance-taxonomy/blob/ca276e39b844d40d85e19bc223765017745eab3f/supplement/54_case_public_supplement.tsv); its SHA-256 is `71a0d3c6e29966fc7f5fd89a3da61b4b969fdbb62e79993c49ef2735dc1d3441`, not the one quoted below, and we have not established that the two files are the same. The manuscript is kept as published.

## Claim

# A Formal Taxonomy of Physical Resonance Mechanisms

Oldrich Dvorak  
Independent researcher  
2026-05-26

## Abstract

Resonance is used across physics for phenomena that share surface features but not necessarily the same mechanism: discrete spectral excitation, open-system scattering poles, injection locking, parametric instability, Fano interference, exceptional points, bound states in the continuum, stochastic rate matching, and Floquet time-crystal response. This paper proposes a formal taxonomy keyed to the load-bearing mathematical object rather than to community vocabulary or morphology. Within the audited corpus, the best top-level split is a four-family taxonomy: F1 closed or effectively Hermitian spectral resonance, F2 open or non-Hermitian pole and quasinormal-mode resonance, F3 nonlinear phase-locking resonance, and F4 Floquet or parametric resonance. Admission into the taxonomy requires five fields for each row: governing object, resonance condition, observable, parameter packet, and demotion test. Cross-domain transfer is graded by an EXACT/ANALOGY gate: EXACT requires the same reduced operator structure or invariant packet up to named boundary conditions, whereas ANALOGY permits behavioral resemblance without mechanism identity. Across 54 documented case tests in the accompanying supplement, including classical, quantum, open-system, nonlinear, driven, many-body, noise-activated, delayed-memory, fractional, nonlocal, non-Markovian, active-matter, and time-crystal examples, no fifth-family survivor is found. The result is a bounded negative-methods claim about the audited corpus, not an exhaustive theorem over future resonance-like phenomena.

Research workflow disclosure. This manuscript was prepared with assistance from the author's Research AI OS platform for source triage, taxonomy-row organization, cross-domain consistency checks, adversarial review, and reproducibility packaging. The author reviewed the claims, selected the final framing, and accepts responsibility for the manuscript. The public taxonomic claim is tied to the archived ledger, source manifest, and validation checks described in the reproducibility and data-availability sections.

## 1. Problem Statement

The word resonance is unusually portable. It can denote a frequency-selective transition in a discrete spectrum, a pole in a scattering amplitude, a damped ringdown mode, a phase-locked nonlinear oscillator, a coefficient-modulated instability tongue, an asymmetric interference line shape, or a robust subharmonic response under periodic driving. That portability is useful in ordinary scientific language, but it is a poor basis for classification. A taxonomy built from labels alone confuses mechanisms that only look similar after plotting an amplitude, spectrum, or response curve.

The central claim of this paper is taxonomic rather than metaphysical. A resonance mechanism should be classified by the mathematical object without which the phenomenon ceases to be the same phenomenon. The proposed top-level families are therefore not "types of plots" or "communities that use the word resonance." They are classes of governing object: closed spectral problems, open spectral poles or quasinormal modes, nonlinear phase dynamics, and periodically driven Floquet or parametric operators.

The bounded result is simple. Under the admissibility contract defined below, the 54 documented case tests in the supplement are absorbed by the four-family structure or demoted to subfamily, boundary packet, adjacent cluster, analogy, or non-resonant dynamics. No tested case forces a fifth top-level family. This statement does not assert that no future discovery could do so. It states that the present audited corpus does not supply one.

This distinction matters because resonance language often expands faster than mechanism language. Without a demotion rule, every named effect with a peak, oscillation, or periodic response becomes a candidate family. With a demotion rule, the question becomes sharper: what is the governing object, what condition makes the response resonant, what observable changes, what parameter packet is required to state the claim, and what failure condition would demote it?

## 2. Admissibility Contract

Any row admitted to the taxonomy must specify five fields.

1. **Governing object.** The load-bearing mathematical object that organizes the phenomenon.
2. **Resonance condition.** The condition under which the effect is expected to occur.
3. **Observable.** The measurable response class.
4. **Parameter packet.** The minimal control and system parameters required to state the prediction.
5. **Demotion test.** The falsifier that would demote the row to analogy, adjacency, or non-resonant dynamics.

The governing-object field is primary. The other four fields prevent ambiguous classification by forcing the row to expose what would actually be measured and what would count against the classification. A line-shape label, for example, is insufficient unless it names the pole, continuum, interference, or response object doing the work. A synchronization label is insufficient unless it names phase dynamics and a lock boundary. A periodically driven response is not automatically Floquet resonance unless the Floquet, monodromy, quasienergy, or instability-tongue object is load-bearing.

Six invariants operationalize the contract.

**T1: mechanism packet invariant.** A resonance claim must name participating degrees of freedom, the relevant spectral or phase object, the coupling or drive, the damping or linewidth or locking range or instability width, and a measurable response variable. If one of those objects is missing, the claim is not a mechanism row.

**T2: family-membership invariant.** A row belongs to a top-level family only by its governing mathematical object: closed spectral, open pole or quasinormal mode, nonlinear phase-locking, or Floquet/parametric. If the claimed family can be removed without destroying the phenomenon, the row is misclassified.

**T3: observable discriminator invariant.** A resonance claim is testable only when it states the observable class expected to change: amplitude peak, absorbed power, linewidth, ringdown decay rate, phase lag, locking order parameter, instability exponent, transmission zero, or another explicit measurable.

**T4: exact-transfer invariant.** Cross-domain reuse is EXACT only when the reduced operator structure or invariant packet survives the transfer, including a named failure boundary. Similar plots or vocabulary alone do not constitute mechanism transfer.

**T5: selection-rule invariant.** Selection-rule language is exact only when a coupling or projection operator is defined and its null or non-null structure enters the prediction. Otherwise, selection-rule wording is heuristic.

**T6: open-system subfamily invariant.** Exceptional points, Fano structures, bound states in the continuum, dark states, and related zero or interference phenomena are subfamily or observable-level statements inside the open family. They are not independent top-level families unless they introduce a distinct governing object.

These invariants are intentionally conservative. They do not attempt to rank the importance of known resonance phenomena. They decide whether a proposed row has enough mechanism content to be classified, transferred across domains, or demoted.

## 3. Four Top-Level Families

### 3.1 F1: Closed or Effectively Hermitian Spectral Resonance

The defining object of F1 is a self-adjoint or effectively closed spectral problem with discrete modes or gaps. Canonical examples include molecular-beam magnetic resonance, bulk nuclear magnetic resonance, and cyclotron resonance. The decisive signature is frequency-selective excitation of a discrete mode structure with an explicit resonance observable and a demotion test that excludes broadband heating or non-specific response.

In Rabi molecular-beam magnetic resonance, the load-bearing object is a discrete Zeeman or Larmor spectral gap; the condition is radio-frequency drive near the Larmor frequency; the observable is transition probability or a beam-intensity dip; the parameter packet includes species, static field, RF amplitude and frequency, transit time, and linewidth; and the demotion test is broadband heating or deflection without a resolved gap [Rabi et al., 1938]. Bulk NMR and cyclotron resonance supply parallel F1 examples, using nuclear spin splitting and carrier cyclotron frequency as the governing objects [Purcell et al., 1946; Dresselhaus et al., 1955].

### 3.2 F2: Open or Non-Hermitian Pole and Quasinormal-Mode Resonance

The defining object of F2 is a complex pole, outgoing-boundary eigenmode, resolvent singularity, Liouvillian or response-generator eigenvalue, or equivalent open-system spectral object. Canonical examples include Breit-Wigner nuclear resonance and black-hole quasinormal modes. Boundary packets and observable overlays such as exceptional points, Fano interference, and bound states in the continuum remain inside F2 when their open-system singular, embedded-state, or interference structure is load-bearing.

Breit-Wigner resonance is classified by an isolated complex S-matrix or resolvent pole, with scattering energy near the pole, cross-section and phase-shift observables, and a parameter packet containing resonance energy, total width, partial widths, channel angular momentum, and background [Wigner, 1946]. Black-hole ringdown is classified by complex quasinormal-mode frequencies with outgoing and ingoing boundary conditions, with ringdown frequencies and damping times as observables [Maggiore, 2008]. Exceptional points require more than generic non-normal gain or loss: the F2 boundary row requires defective non-Hermitian spectral coalescence plus topology evidence, as in the microwave-cavity example of Dembowski et al. [Dembowski et al., 2001].

### 3.3 F3: Nonlinear Phase-Locking Resonance

The defining object of F3 is a reduced nonlinear phase dynamics with explicit detuning, coupling, and a lock or unlock boundary. A peak without phase capture is not enough. Canonical examples include Adler injection locking, van der Pol frequency demultiplication, nonlinear subharmonic entrainment, and Shapiro-step Josephson locking.

In Adler injection locking, the governing object is a phase-reduced nonlinear oscillator; the resonance condition is detuning inside a coupling-defined lock range; the observables include frequency pulling, phase capture, and lock/unlock transition; and demotion occurs when only a linear response peak is present [Adler, 1946]. Van der Pol frequency demultiplication supplies a subharmonic locking case with a self-oscillatory limit cycle [van der Pol and van der Mark, 1927]. Shapiro steps classify through Josephson phase dynamics on a synchronization manifold, not merely through microwave exposure or a transport feature [Shapiro, 1963].

### 3.4 F4: Floquet or Parametric Resonance

The defining object of F4 is a periodically modulated operator, Floquet map, monodromy operator, quasienergy structure, or instability tongue generated by coefficient modulation or periodic driving. Canonical examples include Mathieu-type parametric resonance, Faraday waves, microelectromechanical parametric-resonance tongues, and periodically driven many-body systems where the governing object is explicitly Floquet.

For MEMS parametric-resonance tongues, the load-bearing object is a periodically modulated operator or Mathieu-Floquet monodromy; the condition is crossing an instability tongue; the observable is instability-lobe onset or parametrically excited oscillation; and demotion occurs if the response is direct resonance without tongue structure [Turner et al., 1998]. Faraday-wave classification follows the Floquet instability of a periodically forced free-surface mode, with subharmonic threshold and pattern selection as the critical observable structure [Kumar and Tuckerman, 1994; Chen and Vinals, 1999].

## 4. Exact Transfer Versus Analogy

The taxonomy is also a transfer-discipline rule. EXACT means the same reduced operator structure or invariant packet survives translation between domains, together with a named failure boundary. For example, a pole-governed ringdown in gravitational physics and a pole-governed scattering resonance in another open system may legitimately share F2 structure if the pole description does the explanatory work in both cases.

ANALOGY means the behavior is similar but the governing object changes or remains unspecified. Similar line shapes, instability onsets, oscillatory responses, or synchronization motifs are insufficient for exact transfer unless the operator-level reduction survives. This gate prevents the taxonomy from becoming vocabulary reuse with a technical surface.

The EXACT/ANALOGY distinction also prevents mechanism upgrade. A row can be useful as analogy without becoming evidence for a shared mechanism. Conversely, a row can have the same family classification while differing in physical substrate, domain, and interpretation. The family label is therefore not a claim that the same microscopic cause is operating everywhere. It is a claim that the same class of governing mathematical object is load-bearing.

## 5. Boundary Cases and Adjacent Named Phenomena

The four-family structure remains stable only if common naming traps are handled explicitly.

### 5.1 Exceptional Points, Fano Structures, and Bound States in the Continuum

Exceptional points are not a fifth resonance family. They are a strict F2 boundary packet requiring a defective complex-spectral singularity plus topology evidence. Fano structures are observable overlays inside F2, requiring discrete-continuum interference rather than a new governing-object class [Fano, 1961]. Bound states in the continuum are embedded-state boundary cases inside F2, requiring a zero-leakage or embedded-eigenvalue structure in a radiation continuum rather than ordinary finite-Q guided resonance [Hsu et al., 2013].

This placement is not a downgrade of these effects. It is a refusal to promote subfamily, topology, or observable overlays into parents unless they introduce a new load-bearing object. The audited rows do not supply such an object.

### 5.2 Stochastic, Coherence, and Vibrational Resonance

Stochastic resonance, coherence resonance, and vibrational resonance remain adjacent-but-not-admitted under the present taxonomy. These are real phenomena, and stochastic resonance in particular has a well-defined rate-matching structure in forced bistable systems [Benzi et al., 1983]. The reason for non-admission is narrower: the audited rows do not share a single governing object strong enough to force a fifth deterministic top-level family. In the supplement, they remain a noise-activated and vibration-assisted rate-matching adjacent cluster.

This is a material negative result. The route was examined because these named phenomena appear, at first glance, to be the most natural candidates for a fifth family. They fail to close the mechanism gap because the load-bearing object is rate matching, threshold crossing, or effective barrier modulation rather than a new resonance operator class parallel to F1-F4.

### 5.3 Floquet Discrete Time Crystals

Floquet discrete time crystals belong at the F4 boundary when classification is keyed to the governing mathematical object: the Floquet operator. The subharmonic response mechanism, including many-body eigenstate order, differs from ordinary parametric frequency selection, but it does not introduce a new governing-object class under this taxonomy. The relevant source chain includes review and framework treatments of time crystals, the original Floquet-time-crystal theory papers, realization theory, and dissipative variants [Sacha and Zakrzewski, 2018; Sacha, 2015; Khemani et al., 2016; Else et al., 2016; Yao et al., 2017; Lledo and Szymanska, 2020; Kessler et al., 2021].

This boundary sentence matters because discrete time crystals are one of the strongest apparent challenges to the four-family split. The taxonomy survives only if classification is anchored to governing object rather than to the sociological label attached to the mechanism.

## 6. Corpus and Negative-Methods Result

The count-bearing corpus is the accompanying 54-case TSV supplement, identified by the public file name `formal_resonance_taxonomy_54_case_supplement.tsv` and SHA-256 hash `4538bd9b8efb678547cebd0b7757858a5846ca62192f530f7b2b45156d6376a1`. The supplement contains 54 documented case tests across classical, quantum, open-system, nonlinear, driven, many-body, noise-activated, delayed-memory, fractional, nonlocal, non-Markovian, active-matter, and time-crystal sectors. For Zenodo DOI archive deposition, this TSV is the auditable ancillary artifact for the bounded no-fifth-family claim. The manuscript prints a representative 15-row appendix so that the five-field contract is visible without making the main paper a ledger dump; the TSV is the count-bearing artifact.

Under the 54 case tests, the result is negative discipline rather than taxonomy inflation. No audited row forces a fifth top-level family. Rows either pass into F1-F4, land as F2 boundary packets or observable overlays, become F3/F4 hybrids under named conditions, or demote to adjacent-not-admitted when the governing resonance object is absent.

The negative result is therefore a failed-route census rather than an absence of interesting phenomena. Each route below was included because it is a plausible pressure point against the four-family split. Each fails only in the limited sense relevant here: it does not supply a governing object outside F1-F4 that survives the five-field admission test.

### 6.1 Failed-Route Census

First, open-system named effects were examined as possible fifth-family candidates. Exceptional points, Fano structures, and bound states in the continuum fail as parents because each depends on an F2-compatible open spectral, interference, or embedded-state object rather than a new top-level governing object [Dembowski et al., 2001; Fano, 1961; Hsu et al., 2013].

Second, noise-activated routes were examined because stochastic, coherence, and vibrational resonance have established names and experimentally meaningful observables. They fail to close the top-level mechanism gap in the audited corpus because they organize around rate matching, threshold crossing, or barrier modulation rather than a shared deterministic resonance operator class [Benzi et al., 1983].

Third, non-equilibrium and chaotic routes were examined because response peaks, correlation decay, and collective modes can resemble resonance. Ruelle-Pollicott resonances classify through complex transfer-operator eigenvalues, and quantum-chaotic phase-space response remains compatible with F2 boundary language where an operator-level link is present [Ruelle, 1986; Bohigas et al., 1993]. Active-matter long-range order and related hydrodynamic waves classify only when a stability eigenvalue or mode structure is load-bearing, not when morphology alone is invoked [Toner and Tu, 1995]. Ghost resonance in heterogeneous neuronal pools remains adjacent because the governing object is population rate matching rather than one of the four top-level resonance objects [Balenzuela et al., 2007].

Fourth, delayed, fractional, nonlocal, non-Markovian, and periodically driven active-matter cases were examined because they stress the boundaries of ordinary spectral language. In the supplement ledger, delay and memory cases either classify through complex roots, poles, branch-cut response with a dominant pole, phase-locking variables, Floquet/monodromy structure, or adjacent non-resonant relaxation. They do not supply a source-backed fifth parent.

The census is not a priority ranking among these subjects. It is a mechanism filter. A future fifth-family proposal would have to improve on one of these failures by naming a governing object, stating a resonance condition, identifying an observable, giving the parameter packet, and specifying a demotion test that does not collapse back into F1-F4, analogy, adjacency, or non-resonant dynamics.

## 7. Reproducibility and Data Availability

The reproducibility surface has three parts. The first is the five-field row schema: every counted row must expose governing object, resonance condition, observable, parameter packet, and demotion test. The second is the EXACT/ANALOGY gate: cross-domain transfer is accepted only when a reduced operator structure or invariant packet survives with named boundary conditions. The third is the supplement: the 54-case TSV ledger is the count-bearing artifact for the bounded no-fifth-family claim.

The printed appendix below is representative and intentionally smaller than the ledger. It is included to make the method inspectable in ordinary paper form. The exact 54-row count should be checked against the supplement, not inferred from the appendix length. The supplement hash above is the stable identifier for the count-bearing artifact. All 54 supplement rows carry row-level bibliographic anchors in the `source_anchor` column; the manuscript References section lists sources cited in the narrative body and printed appendix.

No statistical significance, global multiple-testing, or exhaustion claim is made. The result is a bounded audit result over the documented corpus. Reproduction means re-reading the supplement rows against the five-field contract and deciding whether any row contains a governing object outside F1-F4 that also survives its demotion test.

## 8. Scope Discipline

This paper does not claim exhaustive closure over every possible future resonance phenomenon or every broader framework in physics. It states that, for the 54 documented case tests and the admissibility contract above, the best top-level classification is four-family and no tested case forces a fifth family.

The paper also does not claim that resonance is a universal mechanism behind unrelated physical phenomena. It classifies mechanisms after a resonance claim has already supplied a candidate governing object and observable. The taxonomy can support cross-domain comparison, but it does not turn analogy into mechanism evidence.

Finally, the paper does not claim that adjacent-not-admitted phenomena are unimportant or false. Stochastic resonance, coherence resonance, vibrational resonance, measurement-conditioned transitions, active-matter pattern formation, ghost resonance, and fractional relaxation can all be real phenomena. The issue is whether they force a new top-level resonance family under the governing-object rule. In the audited corpus, they do not.

## 9. Limitations

The corpus is broad but finite. The 54-case supplement tests many stress sectors, but it is not a proof over all future mechanisms.

The taxonomy is intentionally coarse at the top level. It separates families by governing object, not by every useful subfamily, application domain, or experimental community.

Hybrid rows require care. Some delayed, non-Markovian, active-matter, and driven open-system rows can contain more than one governing object. In those cases, the row should be classified by the object doing the explanatory work for the stated observable, or marked as hybrid rather than promoted.

The EXACT/ANALOGY gate depends on the quality of the reduced operator statement. Weak source descriptions can force conservative demotion even when a stronger treatment might later support exact transfer.

The noise-activated adjacent cluster is deliberately not promoted here. A future paper could define a rate-matching family, but that would be a different taxonomy decision and would need a governing-object contract that does not collapse into generic stochastic response.

The manuscript is an archive-oriented version, not a complete textbook treatment of each resonance subfield. It prioritizes classification criteria and boundary discipline over exhaustive domain exposition.

## 10. Open Questions

Can the five-field row schema be made machine-readable enough that future resonance claims can be screened reproducibly without manual interpretation?

Is there a principled way to define a noise-activated rate-matching family that is not merely a grab bag of stochastic response phenomena?

How should hybrid rows be ranked when an open-system pole, nonlinear phase variable, and Floquet drive all participate in the same measured response?

Can the EXACT/ANALOGY gate be stress-tested on held-out source corpora outside the present 54 cases without changing the top-level families?

Which instrument-relevant regimes are most likely to benefit from this taxonomy: open-system sensing near exceptional points, parametric amplification, synchronization devices, time-crystal platforms, or active-matter response control?

## 11. Conclusion

The defensible core of the taxonomy is narrow. Physical resonance mechanisms should be classified by governing object; each admitted row should specify governing object, resonance condition, observable, parameter packet, and demotion test; cross-domain transfer should clear an EXACT/ANALOGY gate; boundary effects such as exceptional points, Fano structures, bound states in the continuum, and Floquet time crystals should be placed by their load-bearing object rather than by label; and the 54 documented case tests in the supplement yield no fifth-family survivor.

The result is useful because it is bounded. It does not try to prove that nature contains only four resonance families. It gives a reproducible classification rule for the present corpus and makes the negative evidence visible enough that future fifth-family proposals have a concrete burden: name the governing object, state the resonance condition, identify the observable, provide the parameter packet, and survive the demotion test.

## Appendix A. Representative Printed Stress-Test Ledger

This appendix prints a representative subset of the stress-test corpus used for the bounded claim. The count-bearing 54-case ledger is the accompanying TSV supplement. Each row below is printed with the five admissibility fields: governing object, resonance condition, observable, parameter packet, and demotion test. The family label is downstream of the governing object.

1. **Rabi molecular-beam magnetic resonance:** admitted exact row as F1. Object: discrete Zeeman/Larmor spectral gap. Condition: RF drive near Larmor frequency. Observable: transition probability or beam-intensity dip. Packet: species, static field, RF amplitude/frequency, transit time, linewidth. Demotion: broadband heating or deflection without resolved gap [Rabi et al., 1938].

2. **Bulk NMR in solids:** admitted exact row as F1. Object: nuclear spin splitting in a static field. Condition: RF field tuned to nuclear precession. Observable: absorption or induction signal. Packet: sample, field, RF frequency, coil geometry, relaxation/linewidth. Demotion: thermal response without frequency-selective spin transition [Purcell et al., 1946].

3. **Cyclotron resonance in Si/Ge:** admitted exact row as F1. Object: carrier cyclotron frequency in a magnetic field. Condition: microwave frequency near cyclotron frequency. Observable: microwave absorption versus field/orientation. Packet: material, carrier type, temperature, field strength/orientation, polarization, linewidth. Demotion: Drude rolloff or missing anisotropic cyclotron scaling [Dresselhaus et al., 1955].

4. **Breit-Wigner nuclear resonance:** admitted exact row as F2. Object: isolated complex S-matrix or resolvent pole. Condition: scattering energy near the pole. Observable: cross-section peak and phase-shift behavior. Packet: resonance energy, total width, partial widths, channel angular momentum, background. Demotion: threshold cusp or smooth background artifact [Wigner, 1946].

5. **Black-hole quasinormal modes:** admitted exact row as F2. Object: complex QNM frequencies with outgoing/ingoing boundary conditions. Condition: perturbation projects onto damped QNM spectrum. Observable: ringdown frequencies and damping times. Packet: mass, spin, mode indices, start-time choice, damping time, signal-to-noise. Demotion: generic damped sinusoid without QNM boundary discipline [Maggiore, 2008].

6. **Exceptional point in a microwave cavity:** boundary row inside F2. Object: defective non-Hermitian spectral branch point. Condition: controls tune to an EP and a loop encircles it. Observable: eigenvalue/eigenvector coalescence and interchange. Packet: two controls, complex eigenvalues, loop geometry, field-pattern reconstruction. Demotion: generic non-normal gain/loss without coalescence and topology [Dembowski et al., 2001].

7. **Optical bound state in the continuum:** boundary row inside F2. Object: embedded eigenvalue or zero-leakage state in a radiation continuum. Condition: radiation amplitudes cancel while the mode remains embedded. Observable: trapped light or divergent Q. Packet: geometry, wave vector, symmetry/interference channel, leakage amplitudes, Q scaling. Demotion: ordinary finite-Q guided resonance [Hsu et al., 2013].

8. **Fano autoionization line shape:** observable-overlay row inside F2. Object: discrete-continuum interference. Condition: discrete autoionizing level overlaps a continuum. Observable: asymmetric line shape and phase shift. Packet: resonance energy, width, asymmetry parameter, continuum channel, background amplitude. Demotion: line-shape naming without pole-plus-continuum decomposition [Fano, 1961].

9. **Adler injection locking:** admitted exact row as F3. Object: phase-reduced nonlinear oscillator. Condition: detuning lies inside coupling-defined lock range. Observable: frequency pulling, phase capture, lock/unlock transition. Packet: free-running frequency, injected frequency, coupling strength, damping, lock range. Demotion: linear response peak without phase capture or phase-slip boundary [Adler, 1946].

10. **Van der Pol frequency demultiplication:** admitted exact row as F3. Object: self-oscillatory limit cycle with nonlinear phase locking. Condition: forcing falls inside a subharmonic locking tongue. Observable: demultiplied or entrained output frequency. Packet: forcing frequency/amplitude, autonomous frequency, nonlinear damping parameters. Demotion: passive harmonic response without autonomous phase dynamics [van der Pol and van der Mark, 1927].

11. **Shapiro steps in Josephson tunneling:** admitted exact row as F3. Object: Josephson phase dynamics on a synchronization manifold. Condition: AC Josephson frequency locks to the microwave drive. Observable: constant-voltage steps in the current-voltage curve. Packet: RF frequency/power, DC bias, critical current/damping, step index. Demotion: cavity or transport features without Josephson phase locking [Shapiro, 1963].

12. **MEMS parametric-resonance tongues:** admitted exact row as F4. Object: periodically modulated operator or Mathieu-Floquet monodromy. Condition: drive frequency and modulation depth cross an instability tongue. Observable: instability-lobe onset and parametrically excited oscillation. Packet: natural frequency, drive frequency, modulation amplitude, damping, order. Demotion: direct resonance without Floquet tongue structure [Turner et al., 1998].

13. **Faraday waves:** admitted exact row as F4. Object: Floquet instability of a periodically forced free-surface mode. Condition: vertical forcing crosses subharmonic threshold. Observable: standing-wave onset and pattern selection. Packet: drive frequency, acceleration, fluid depth, viscosity, surface tension, wave number. Demotion: pattern formation without subharmonic threshold or mode-selection structure [Kumar and Tuckerman, 1994; Chen and Vinals, 1999].

14. **Discrete time crystal:** admitted exact row at the F4 boundary. Object: Floquet many-body evolution operator with robust subharmonic orbit. Condition: drive plus disorder/interactions stabilizes response at a multiple of the drive period. Observable: long-lived subharmonic temporal correlations. Packet: drive sequence/period, disorder, interaction scale, lifetime/robustness window. Demotion: transient or fine-tuned period doubling [Zhang et al., 2017; Choi et al., 2017; Sacha and Zakrzewski, 2018; Khemani et al., 2016; Else et al., 2016; Yao et al., 2017].

15. **Stochastic resonance:** adjacent-not-admitted row. Object: noise-assisted switching or Kramers-rate matching, not one of the four deterministic top-level objects. Condition: noise tunes switching timescale to weak periodic forcing. Observable: signal-to-noise or spectral-power enhancement. Packet: barrier, forcing period/amplitude, noise intensity, switching-rate estimate. Demotion: keep adjacent unless a separate noise-activated rate-matching family is intentionally added [Benzi et al., 1983].

## References

Adler, R. (1946). A study of locking phenomena in oscillators. *Proceedings of the IRE*, 34, 351-357. https://doi.org/10.1109/JRPROC.1946.229930

Balenzuela, P., Garcia-Ojalvo, J., Manjarrez, E., Martinez, L., & Mirasso, C. R. (2007). Ghost resonance in a pool of heterogeneous neurons. *Biosystems*, 89, 166-172. https://doi.org/10.1016/j.biosystems.2006.04.014

Benzi, R., Sutera, A., & Vulpiani, A. (1983). The mechanism of stochastic resonance. *SIAM Journal on Applied Mathematics*, 43, 565-578. https://doi.org/10.1137/0143037

Bohigas, O., Tomsovic, S., & Ullmo, D. (1993). Manifestations of classical phase space structures in quantum mechanics. *Physics Reports*, 223, 43-133. https://doi.org/10.1016/0370-1573(93)90109-Q

Chen, P., & Vinals, J. (1999). Amplitude equation and pattern selection in Faraday waves. *Physical Review E*, 60, 559-570. https://doi.org/10.1103/PhysRevE.60.559

Choi, S., Choi, J., Landig, R., Kucsko, G., Zhou, H., Isoya, J., Jelezko, F., Onoda, S., Sumiya, H., Khemani, V., von Keyserlingk, C., Yao, N. Y., Demler, E., & Lukin, M. D. (2017). Observation of discrete time-crystalline order in a disordered dipolar many-body system. *Nature*, 543, 221-225. https://doi.org/10.1038/nature21426

Dembowski, C., Graf, H.-D., Harney, H. L., Heine, A., Heiss, W. D., Rehfeld, H., & Richter, A. (2001). Experimental observation of the topological structure of exceptional points. *Physical Review Letters*, 86, 787-790. https://doi.org/10.1103/PhysRevLett.86.787

Dresselhaus, G., Kip, A. F., & Kittel, C. (1955). Cyclotron resonance of electrons and holes in silicon and germanium crystals. *Physical Review*, 98, 368-384. https://doi.org/10.1103/PhysRev.98.368

Else, D. V., Bauer, B., & Nayak, C. (2016). Floquet time crystals. *Physical Review Letters*, 117, 090402. https://doi.org/10.1103/PhysRevLett.117.090402

Fano, U. (1961). Effects of configuration interaction on intensities and phase shifts. *Physical Review*, 124, 1866-1878. https://doi.org/10.1103/PhysRev.124.1866

Hsu, C. W., Zhen, B., Lee, J., Chua, S.-L., Johnson, S. G., Joannopoulos, J. D., & Soljacic, M. (2013). Observation of trapped light within the radiation continuum. *Nature*, 499, 188-191. https://doi.org/10.1038/nature12289

Kessler, H., Kongkhambut, P., Georges, C., Mathey, L., Cosme, J. G., & Hemmerich, A. (2021). Observation of a dissipative time crystal. *Physical Review Letters*, 127, 043602. https://doi.org/10.1103/PhysRevLett.127.043602

Khemani, V., Lazarides, A., Moessner, R., & Sondhi, S. L. (2016). Phase structure of driven quantum systems. *Physical Review Letters*, 116, 250401. https://doi.org/10.1103/PhysRevLett.116.250401

Kumar, K., & Tuckerman, L. S. (1994). Parametric instability of the interface between two fluids. *Journal of Fluid Mechanics*, 279, 49-68. https://doi.org/10.1017/S0022112094003812

Lledo, C., & Szymanska, M. H. (2020). A dissipative time crystal with or without Z2 symmetry breaking. *New Journal of Physics*, 22, 075002. https://doi.org/10.1088/1367-2630/ab9ae3

Maggiore, M. (2008). Physical interpretation of the spectrum of black hole quasinormal modes. *Physical Review Letters*, 100, 141301. https://doi.org/10.1103/PhysRevLett.100.141301

Purcell, E. M., Torrey, H. C., & Pound, R. V. (1946). Resonance absorption by nuclear magnetic moments in a solid. *Physical Review*, 69, 37-38. https://doi.org/10.1103/PhysRev.69.37

Rabi, I. I., Zacharias, J. R., Millman, S., & Kusch, P. (1938). A new method of measuring nuclear magnetic moment. *Physical Review*, 53, 318. https://doi.org/10.1103/PhysRev.53.318

Ruelle, D. (1986). Resonances of chaotic dynamical systems. *Physical Review Letters*, 56, 405-407. https://doi.org/10.1103/PhysRevLett.56.405

Sacha, K. (2015). Modeling spontaneous breaking of time-translation symmetry. *Physical Review A*, 91, 033617. https://doi.org/10.1103/PhysRevA.91.033617

Sacha, K., & Zakrzewski, J. (2018). Time crystals: a review. *Reports on Progress in Physics*, 81, 016401. https://doi.org/10.1088/1361-6633/aa8b38

Shapiro, S. (1963). Josephson currents in superconducting tunneling: The effect of microwaves and other observations. *Physical Review Letters*, 11, 80-82. https://doi.org/10.1103/PhysRevLett.11.80

Toner, J., & Tu, Y. (1995). Long-range order in a two-dimensional dynamical XY model: How birds fly together. *Physical Review Letters*, 75, 4326-4329. https://doi.org/10.1103/PhysRevLett.75.4326

Turner, K. L., Miller, S. A., Hartwell, P. G., MacDonald, N. C., Strogatz, S. H., & Adams, S. G. (1998). Five parametric resonances in a microelectromechanical system. *Nature*, 396, 149-152. https://doi.org/10.1038/24122

van der Pol, B., & van der Mark, J. (1927). Frequency demultiplication. *Nature*, 120, 363-364. https://doi.org/10.1038/120363a0

Wigner, E. P. (1946). Resonance reactions and anomalous scattering. *Physical Review*, 70, 15-33. https://doi.org/10.1103/PhysRev.70.15

Yao, N. Y., Potter, A. C., Potirniche, I.-D., & Vishwanath, A. (2017). Discrete time crystals: Rigidity, criticality, and realizations. *Physical Review Letters*, 118, 030401. https://doi.org/10.1103/PhysRevLett.118.030401

Zhang, J., Hess, P. W., Kyprianidis, A., Becker, P., Lee, A., Smith, J., Pagano, G., Potirniche, I.-D., Potter, A. C., Vishwanath, A., Yao, N. Y., & Monroe, C. (2017). Observation of a discrete time crystal. *Nature*, 543, 217-220. https://doi.org/10.1038/nature21413


## Reproducibility

There is no script to run. Read the table of 54 cases linked in the correction above and check each row against its cited source: governing object, resonance condition, observable, parameter packet and demotion test.

## License

Content: `CC-BY-4.0`
Code: `Apache-2.0`
