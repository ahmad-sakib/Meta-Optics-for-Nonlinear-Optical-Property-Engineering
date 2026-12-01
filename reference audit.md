

# Sections 1.1 and 1.2 — Re-verified citation audit

## Section 1.1 — Time–Bandwidth Product and Q-Boosting

### [1] Guixin Li, Shuang Zhang, and T. Zentgraf — _Nonlinear photonic metasurfaces_, Nat. Rev. Mater. 2, 17010 (2017), DOI: 10.1038/natrevmats.2017.10

**Manuscript claim supported by the citation:**
The citation is used for two statements: (i) resonant nonlinear films are constrained by fundamental nonlinear phase-matching/light–matter-interaction limitations, and (ii) a review provides the broad nonlinear-metasurface context for conversion-efficiency limitations.

**What the paper reports:**
The review discusses field confinement, resonant enhancement, plasmonic and dielectric platforms, nonlinear polarization scaling, phase matching, and the difficulty of efficient harmonic conversion in subwavelength films. It is a review rather than a single experimental demonstration. Relevant discussion appears in the sections on nonlinear enhancement and resonant metasurfaces.

**Critical assessment:**
The source supports the general interpretation that subwavelength interaction length and resonant enhancement create coupled efficiency, bandwidth, and phase-matching constraints. It does **not** provide the manuscript's specific conversion-efficiency, $Q$, field-enhancement, or bulk-comparison numbers.

**Verdict: Partially Supported.**

**Recommended correction:**
Retain [1] for the general review statement and add primary references for any exact numerical limits or efficiency values. Do not present a review-derived number as a standalone experimental benchmark.

---

### [9] P. Shafirin, V. V. Zubyuk, A. A. Fedyanin, and M. R. Shcherbakov — _Nonlinear response of Q-boosting metasurfaces beyond the time-bandwidth limit_, Nanophotonics 11, 4053–4061 (2022), DOI: 10.1515/nanoph-2022-0082

**Manuscript claims supported by the citation:**
1. Conventional static resonators impose a time–bandwidth trade-off.
2. Q-boosting can dynamically increase THG while avoiding a permanently narrow static resonance.

**What the original paper reports:**
The paper uses an asymmetric Si–Ge dual-pillar metasurface driven by an ultrafast optical control pulse. Carrier excitation in Ge approximately restores symmetry and suppresses radiative loss. In the lossless model, the quality factor changes from $Q_{-\infty}=160$ to $Q_{+\infty}=480$; with realistic carrier absorption, the dynamic $Q$ is only about 235. The paper reports simulated THG spectral-peak enhancement of 8× and spectrally integrated enhancement of 4.5× in the lossless case, while realistic-loss enhancements are approximately 1.9×–2.3×. These are discussed in the theory/results and figures, and the work is simulation-based for the THG enhancement rather than an experimental $Q=2\times10^4$ demonstration.

**Critical assessment:**
The time–bandwidth discussion is directly supported. However, the manuscript's sentence describing “interference between supermodes to decouple radiative and non-radiative losses” and the $Q=2\times10^4$, $Q=10^5$, 20×, 10-nm bandwidth, off-resonance comparison are not supported. The device is Si–Ge, not a silicon-only symmetry-protected-BIC metasurface; the stated $Q$ values belong to other experimental systems. The manuscript also gives an unsupported absolute $1\times10^{-6}$ dimensionless THG efficiency in the Q-boosting discussion.

**Verdict: Misrepresented for the numerical/material paragraph; Supported for the general time–bandwidth principle.**

**Recommended correction:**
Rewrite the Q-boosting paragraph as:

> “Shafirin et al. proposed dynamic Q-boosting in an asymmetric Si–Ge dual-pillar metasurface. An ultrafast control pulse modifies the Ge permittivity, restoring symmetry and changing the simulated $Q$ from 160 to 480 (or to about 235 with carrier absorption). Simulations predict approximately 8× peak THG enhancement and 4.5× spectrally integrated enhancement in the lossless model, with smaller net gains under realistic loss.”

Remove [9] from the claimed $Q=2\times10^4$, $10^5$, 20×, or 10-nm values unless the manuscript cites other sources that specifically report them.

---

### [10] A. Fedotova et al. — _Lithium niobate meta-optics_, ACS Photonics 9, 3745–3763 (2022), DOI: 10.1021/acsphotonics.2c00835

**Manuscript claim supported by the citation:**
Lithium-niobate metasurfaces exhibit a reported SHG conversion efficiency of about $2\times10^{-5}$ and remain limited by subwavelength interaction volume and resonance/phase-matching constraints.

**What the paper reports:**
The review gives quality-factor scaling $\eta_{\rm SHG}\propto Q_{\rm FW}^{2}Q_{\rm SH}^{2}$ in the discussion of nonlinear nanostructures (review text around the SHG section). It also compares LiNbO$_3$ metasurface studies in Table 2. The table lists an experimental 1D DBR metasurface at 1548-nm pump wavelength with $\eta(P_{\rm SH}/P_{\rm FW}^{2})=4.09\times10^{-8}$ and a quantity $P_{\rm SHG}/P_{\rm FW}=2.13\times10^{-5}$. A simulated 2D-stack BIC case also lists $P_{\rm SHG}/P_{\rm FW}=2.45\times10^{-5}$; a separate simulated BIC case gives $P_{\rm SHG}/P_{\rm FW}=1.48\times10^3$ and is clearly not a physically equivalent dimensionless experimental efficiency. Table 2 (PDF p. 18) and the surrounding discussion (PDF pp. 18–19) are the relevant locations.

**Critical assessment:**
The $2.13\times10^{-5}$ or $2.45\times10^{-5}$ values are supported as case-specific values in the review, but $2\times10^{-5}$ must not be presented as a universal best or as a dimensionless conversion efficiency without identifying the measured quantity and normalization. The review also notes that the highest reported LN quality factors are only around $10^3$, not $10^4$ or $10^5$, and that high-$Q$ operation reduces bandwidth. The manuscript's “limited by the Purcell factor and $\chi^{(2)}$ tensor” is plausible but [10] supports the general nonlinear-volume and resonance argument better than a specific Purcell-factor claim.

**Verdict: Partially Supported.**

**Recommended correction:**
Qualify the value:

> “Representative reported experimental LN-metasurface SHG values include $P_{\rm SHG}/P_{\rm FW}\approx2.1\times10^{-5}$ for a specific 1548-nm device, while other studies report different normalized or simulated efficiencies.”

Specify whether “$2\times10^{-5}$” is power ratio, peak-power conversion efficiency, or pump-normalized efficiency. Do not mix Table 2 columns in Section 1.1.

---

### [11] Bernhard Reineke Matsudo et al. — _Efficient frequency conversion with geometric phase control in optical metasurfaces_, Adv. Sci. 9, 2022, DOI: 10.1002/advs.202104508

**Manuscript claims supported by the citation:**
Geometric-phase control enables THG wavefront control; the paper reports THG conversion efficiency and diffraction efficiency.

**What the paper reports:**
The conclusion reports an average-power nonlinear conversion efficiency $\eta_{\rm THG}=(P_{\rm THG}/P_{\rm in}^{3})\approx10^{-4}\,{\rm W^{-2}}$ for circularly polarized excitation (PDF p. 21). It reports a peak-power efficiency $\approx10^{-14}\,{\rm W^{-2}}$ for the corresponding peak-power definition. Experimentally, quasi-BIC modes were weak and the magnetic Mie response dominated. Figure 5 and the accompanying text report approximately 90% THG diffraction efficiency in co-polarization for selected periods and approximately 80% in cross-polarization (PDF pp. 19–21).

**Critical assessment:**
The paper strongly supports the geometric-phase THG conversion and diffraction-control claims. It supports 85% only as an approximate midpoint or broad summary of 80–90%; it does not show a universal 85% efficiency for every polarization, period, and wavelength. The manuscript's description of quasi-BIC phase matching must be qualified because the authors explicitly find that the magnetic Mie resonance dominates experimentally.

**Verdict: Supported for the major claims; Partially Supported for the exact 85% and quasi-BIC wording.**

**Recommended correction:**
Use “up to approximately 90% in co-polarization and 80% in cross-polarization” and retain $10^{-4}\,{\rm W^{-2}}$ with the exact average-power normalization. State that the device was nominally quasi-BIC-assisted but experimentally dominated by a magnetic Mie resonance.

---

### [12] Jongwon Lee — “Quantum imaging with ultra-thin metasurfaces,” _Light: Science & Applications_ 14 (2025), DOI: 10.1038/s41377-025-01830-0

**Manuscript claim supported by the citation:**
“Metasurfaces achieving a $10^4$-fold resolution improvement over bulk crystals demonstrate that classical phase-matching limits can be bypassed.”

**What the paper reports:**
The supplied 3-page article/perspective discusses quantum and nonlinear metasurface imaging concepts. No $10^4$-fold measured resolution comparison to bulk crystals is reported in the accessible text. It does discuss correlation-based or quantum-enhanced imaging in general.

**Critical assessment:**
The numerical resolution claim and the bulk-crystal comparison are not established by this source. This is the clearest unsupported citation in Section 1.1.

**Verdict: Unsupported.**

**Recommended correction:**
Remove [12] from the $10^4$-fold sentence until a primary result is identified and verified. Cite [12] only for conceptual quantum-imaging possibilities, or replace it with a source containing an explicit measured resolution metric and defined comparison baseline.

---

### [13] C. Schlickriede et al. — _Nonlinear imaging with all-dielectric metasurfaces_, Nano Letters 20, 2020, DOI: 10.1021/acs.nanolett.0c01105

**Manuscript claim supported by the citation:**
All-dielectric nonlinear THG imaging can be performed and may have conversion efficiency of the order $10^{-6}$.

**What the paper reports:**
The silicon metalens converts a $1550$-nm pump to a third-harmonic image and demonstrates generalized nonlinear Gaussian-lens behavior and higher-order spatial correlations. The experimental THG conversion efficiency is reported as “of the order of $10^{-6}$” (abstract/results, PDF pp. 1–3). A simulated or separate nonlinear-conversion discussion mentions $48\%$, but this must not be combined with the measured THG efficiency.

**Critical assessment:**
The source directly supports nonlinear THG imaging and the order-$10^{-6}$ experimental conversion value. It does not support the manuscript's claim that this quantity is a normalized $10^{-6}\,{\rm W^{-2}}$ THG efficiency. Its imaging result is a distinct measurement from [11].

**Verdict: Supported for imaging and order of magnitude; Partially Supported for normalization.**

**Recommended correction:**
State clearly that [13] reports “conversion efficiency of order $10^{-6}$” and that this is different from the $10^{-4}\,{\rm W^{-2}}$ result in [11]. Do not combine the two into a single THG benchmark without a consistent efficiency definition.

## Section 1.2 — NA–Bandwidth Trade-off and Strehl Ratio Bounds

### [14] Yueqiang Hu et al. — _Asymptotic dispersion engineering for ultra-broadband meta-optics_, Nat. Commun. 14, 7591 (2023), DOI: 10.1038/s41467-023-42268-5

**Manuscript claims supported by the citation:**
The original main article is used to support asymptotic dispersion engineering, 400–1000-nm operation, low-NA broadband performance, and pulse-dispersion context.

**What is available:**
The file supplied in the workspace is the author correction, not the original article. It corrects the arrangement of Supplementary Fig. S10 and states that no other supplementary modifications were made. The correction contains no device bandwidth, NA, Strehl, or focal-shift measurements.

**Critical assessment:**
The manuscript cannot be verified from the supplied [14] file. The general topic is consistent with the citation to the original article, but exact 400–1000-nm and $NA=0.24$ values require the main Nature Communications article and its supplementary figures.

**Verdict: Unverified for exact numerical claims; the correction is not the underlying source.**

**Recommended correction:**
Obtain the original [14] PDF and verify every 400–1000-nm, NA, bandwidth, efficiency, and pulse-duration statement against the main text and figures. Until then, remove exact performance claims tied specifically to [14].

---

### [15] S. Shrestha, A. C. Overvig, M. Lu, A. Stein, and N. Yu — _Broadband achromatic dielectric metalenses_, Light Sci. Appl. 7, 51 (2018), DOI: 10.1038/s41377-018-0078-x

**Manuscript claim supported by the citation:**
Moderate-NA achromatic metalenses can operate across a 450-nm bandwidth.

**What the paper reports:**
The paper reports silicon-nitride broadband achromatic metalenses operating approximately from 1200 to 1650 nm, i.e. 450 nm of continuous bandwidth. The main device has $NA=0.24$ and 100-$\mu$m aperture. It demonstrates diffraction-limited performance over the measured band.

**Critical assessment:**
The source directly supports the 450-nm bandwidth and $NA=0.24$ pairing. It does not support a 1.5-$\mu$m or 2-mm-lens focal shift, because that is a later device. It should not be described as a visible lens: the demonstrated band is near-infrared.

**Verdict: Supported for $NA=0.24$, 450-nm bandwidth, diffraction-limited operation.**

**Recommended correction:**
Qualify the wavelength as 1200–1650 nm and do not attach visible-band Strehl or OCT focal-shift numbers to this device.

---

### [16] W. T. Chen, A. Y. Zhu, J. Sisler, Z. Bharwani, and F. Capasso — _A broadband achromatic polarization-insensitive metalens consisting of anisotropic nanostructures_, Nat. Commun. 10, 1392 (2019), DOI: 10.1038/s41467-019-08305-y

**Manuscript claims supported by the citation:**
Broadband achromatic and polarization-insensitive visible operation.

**What the paper reports:**
The main metalens has $NA=0.2$, diameter 26.4 $\mu$m, and operates over 460–700 nm. The abstract reports a focal-length shift of only 9%; the paper reports a small focal shift around 6 $\mu$m and states that the achromatic metalens is diffraction-limited. It also demonstrates a 120-$\mu$m-diameter lower-NA imaging device.

**Critical assessment:**
The paper supports visible achromatic operation, polarization insensitivity, and near-diffraction-limited performance. It does not report the manuscript's 1.5-$\mu$m focal shift for a 2-mm lens, a Strehl ratio of 0.8, or a high-NA/broadband combination.

**Verdict: Supported for the achromatic visible range and low/moderate NA; Misrepresented if used for Strehl or high-NA claims.**

**Recommended correction:**
Describe the source as $NA=0.2$, 460–700 nm, 26.4-$\mu$m diameter, with diffraction-limited spots and small focal shift. Use [17] or another primary source for 2-mm-lens focal shift data.

---

### [17] Zhaoyi Li, R. Pestourie, J.-S. Park, Y.-W. Huang, S. G. Johnson, and F. Capasso — _Inverse design enables large-scale high-performance meta-optics reshaping virtual reality_, Nat. Commun. 13, 312 (2022), DOI: 10.1038/s41467-022-29973-3

**Manuscript claims supported by the citation:**
A 2-mm, $NA=0.7$ inverse-designed achromatic metalens is demonstrated; RGB focusing efficiency is approximately 15%; focal shift is only about 1.5 $\mu$m for the 2-mm RGB device.

**What the paper reports:**
Figure 3 and the results text describe a 2-mm-diameter, polarization-insensitive RGB-achromatic metalens with $NA=0.7$, design wavelengths 488, 532, and 658 nm, measured absolute focusing efficiency approximately 15%, and maximum focal shift 1.5 $\mu$m (about 0.15% of focal length). The 1-cm design is also included. Figure 4 discusses six-wavelength polychromatic operation, with efficiencies of approximately 8–15% depending on aperture and NA.

**Critical assessment:**
This source strongly supports the inverse-design, aperture, NA, efficiency, and 1.5-$\mu$m focal-shift figures. However, the manuscript incorrectly applies the 460–700-nm statement to this 1.5-$\mu$m device. The 488/532/658-nm RGB device does not demonstrate 240-nm continuous achromatic coverage. The paper does not report a measured Strehl ratio or the manuscript's 0.5–0.7 band-edge degradation. It is also not evidence for a 5-mm target or 80% application requirement, which are outside the paper.

**Verdict: Supported for the reported 2-mm RGB design; Misrepresented if presented as 460–700-nm broadband achromatic performance or Strehl evidence.**

**Recommended correction:**
Write: “A 2-mm inverse-designed $NA=0.7$ RGB-achromatic lens showed approximately 15% absolute focusing efficiency and 1.5-$\mu$m maximum focal shift at 488, 532, and 658 nm.” Separate the Strehl claim and set it only when PSF data are available.

---

### [18] X. Zou et al. — _Imaging based on metalenses_, PhotoniX 1, 1–24 (2020), DOI: 10.1186/s43074-020-00007-9

**Manuscript claim supported by the citation:**
The literature includes a near-unity-NA metalens at $NA>0.99$.

**What the paper reports:**
This review describes high-NA metalenses and cites Paniagua-Dominguez et al. for a near-unity $NA>0.99$ silicon-based metalens. It also discusses immersion metalenses with $NA$ 1.1, 1.48, and 1.73. These are generally single-wavelength demonstrations and not broadband achromatic designs.

**Critical assessment:**
The source supports the existence of high-NA, not broadband high-NA, metalenses. It does not establish a 0.99-NA achromatic or Strehl performance metric.

**Verdict: Partially Supported.**

**Recommended correction:**
State that “a review catalogs near-unity-NA designs,” and cite the original primary study for any exact NA, wavelength, immersion condition, and efficiency. Do not imply simultaneous octave bandwidth or broadband image quality.

---

### [19] A. Dorrah — “Compound meta-optics: there is plenty of room at the top,” Nanophotonics 14, 3835–3849 (2025), DOI: 10.1515/nanoph-2024-0772

**Manuscript claim supported by the citation:**
Compound/cascaded meta-optics can improve efficiency or reduce the limitations of a single high-NA metasurface.

**What the paper reports:**
The paper/perspective discusses multilayer and compound meta-optics, degrees of freedom, system-level performance, and routes beyond conventional single-metasurface limitations.

**Critical assessment:**
It supports the general compound-optics concept. It does not provide a 1.3× efficiency gap factor, a 60% biomedical efficiency benchmark, or a specific multiphoton endoscope device. The 1.3× gap is an application-level comparison and not a direct result of [19].

**Verdict: Partially Supported.**

**Recommended correction:**
Use [19] only for compound/cascaded architecture and motivation. Supply primary experimental sources for any exact efficiency, NA, bandwidth, or focal-shift comparison.

---

### [20] Kai Ou et al. — _Broadband achromatic metalens in mid-wavelength infrared_, Laser & Photonics Reviews 15 (2021), DOI: 10.1002/lpor.202100020

**Manuscript claim supported by the citation:**
Low-NA broadband metasurface designs may help maintain focal shift for OCT or MWIR imaging.

**Critical assessment:**
The cited PDF is absent from the supplied folder and was not adequately available for verification. No manuscript numerical claim should be attributed to [20] until the original article is read.

**Verdict: Unverified.**

**Recommended correction:**
Obtain the PDF and verify MWIR wavelength range, NA, aperture, focal shift, efficiency, and whether the device is relevant to OCT. Until then, remove [20] as evidence for the exact OCT sentence.

---

# Overall summary of the Sections 1.1 and 1.2 audit

## Citations appearing in the two sections

Sections 1.1 and 1.2 contain the following unique citations:

- **Section 1.1:** [1], [9], [10], [11], [12], [13]
- **Section 1.2:** [14], [15], [16], [17], [18], [19], [20]

No additional numbered reference is cited directly within the body text of these two sections.

## Highest-priority corrections

1. **[9] is the major misattribution.** Remove $Q=2\times10^4$, $10^5$, 20× enhancement, 10-nm bandwidth, silicon-only BIC, and off-resonance baseline from this source. Replace them with the actual Si–Ge dynamic Q-boosting values: $Q=160\to480$ losslessly or about 235 with realistic absorption.
2. **[12] does not support $10^4$-fold resolution.** Replace or remove this quantitative statement.
3. **[10] and [11] must distinguish efficiency definitions.** [10] contains pump-normalized and power-ratio entries; [11] explicitly distinguishes average-power $10^{-4}\,{\rm W^{-2}}$ from peak-power $10^{-14}\,{\rm W^{-2}}$.
4. **[13] reports order-$10^{-6}$ THG imaging conversion, not $10^{-4}\,{\rm W^{-2}}$.** Keep these benchmarks separate.
5. **[14] is only an author correction in the supplied folder.** The original article's performance claims are unverified.
6. **[17] supports a 2-mm, $NA=0.7$, 488/532/658-nm RGB result with 15% efficiency and 1.5-$\mu$m focal shift.** It does not support the stated 460–700-nm broad-band combination or a Strehl ratio.
7. **[16] supports low-NA $460$–$700$-nm achromatic operation, not high-NA broadband performance.**
8. **[20] remains unverified** because no PDF was present in the workspace.
9. The manuscript contains Strehl ratios, band-edge degradation, application thresholds, and target efficiency values that are not explicitly sourced in [14]–[20]. These need separate primary references or should be explicitly labeled as engineering requirements/model assumptions rather than experimental findings.