# Referee report, round 1

**Manuscript:** Little Red Dots Constrain the Number of Black Hole Seeds but Not Their Origin (version 1)

**Recommendation:** major revision

## Summary

The paper asks whether Little Red Dot (LRD) demographics can identify the origin of black hole seeds. One stochastic growth model is run for three channels (Population III, direct collapse, runaway collisions) and two readings of LRDs (dusty AGN, black hole envelope). It is fitted to optical luminosity functions, broad-line mass functions and one halo mass, and the channels are compared by Bayesian evidence. The authors conclude that the channels are nearly degenerate unless accretion is Eddington-limited, that heavy seeds must be common, and that accretion rates and low-mass black holes carry the missing information.

The question is timely and the approach has real strengths: one growth law for every channel, observables close to the measured ones, mock tests, and open code and results. The input tables I checked (Rinaldi Table 2, Taylor Tables 2 and 6, Kokorev Table 2, and the Lin and Zhang halo masses) match the sources, the maximum likelihoods I recomputed from the stored fits match the text, and the 50 references I looked up all exist and match their DOIs.

I cannot recommend publication yet. The central claim, that growth erases the memory of the seed, depends on an imposed ceiling on black hole mass whose role the paper does not discuss (M1). In my tests without that ceiling the degeneracy is broken for both engines. The seed-density limit is largely set by priors (M3), the Eddington-limited result is conditional on one efficiency (M2), and the model has not been compared with the published Eddington ratios of the objects it fits (M7).

*How I tested.* I ran the submitted code on a copy, changing only what is stated. My refits used 200 live points, one halo sample unless stated, and your priors otherwise. They are indicative, and you should repeat them at full settings.

## Major comments

### M1. The degeneracy is produced by the ceiling M_BH ≤ f_cap M_h, not by accretion alone

Section 3.2 introduces the ceiling in half a sentence and it is not mentioned again as a driver of the results. In your baseline posteriors it controls them:

- **Most model LRDs sit on the ceiling.** From 120 posterior draws per model, the weighted fraction of LRDs with log L_5100 > 43 whose mass is within 0.02 dex of f_cap M_h is 0.80–0.93 (posterior medians) for every channel, both engines, at z = 5.5 and z = 8. Their masses are then f_cap M_h whatever the seed was. This is why the seed mass is forgotten, and why the predictions of the three channels coincide in Figure 3.
- **Removing the ceiling changes the conclusion.** I repeated the fits with log f_cap fixed near −0.8, so that the ceiling hardly acts. The fraction of LRDs on it at z = 5.5 (AGN) drops to under 1 per cent for direct collapse and 14 per cent for Population III. The table below gives the result.

  Without the ceiling, direct collapse is preferred over Population III at a level you call strong, with either engine and with accretion up to 10^1.5 times Eddington. The best ln L of Population III (AGN) falls from −8.5 to −11.8, while that of direct collapse stays near −7. In fairness, ln Z falls for the models I tested (for direct collapse with the AGN engine from −21.5 to −25.5), so within this model the data favour having a ceiling. But then the finding is "LRDs are degenerate in seed channel if black hole mass is tied to halo mass by a ceiling", which is a different statement from "accretion compensates for the seed mass". Conclusion 3 ("the degeneracy is caused by super-Eddington accretion") is incomplete as it stands.
- **The capped black holes break the model's own mass–luminosity link.** In `grow`, the mass increment is truncated to the room below the ceiling, but the luminosity is still computed from the untruncated ṁ. A capped black hole therefore shines at, for example, 10 times Eddington while gaining almost no mass. The same steps are counted as super-Eddington time in Section 5.3 and Figure 6. If the excess gas is expelled before it radiates, the luminosity must drop. If it radiates, the mass must grow unless the efficiency is much higher than 0.1. In the third row of the table I set the final luminosity by the mass actually gained in the last step. The preference between direct collapse and Population III then stays within your noise scale, so this correction alone does not break the degeneracy, but it moves ln B by up to about 1 and has to be made.

| Fit | ln B(DC/PopIII), AGN | ln B(DC/runaway), AGN | ln B(DC/PopIII), envelope |
|---|---|---|---|
| Your baseline | +0.3 | +2.1 | +1.2 |
| No effective ceiling | +3.8 | +3.4 | +5.2 |
| Ceiling kept, luminosity follows the actual mass gain | −0.7 | +1.7 | +1.5 |

The error on each entry from the sampler is about 0.3.

Requested: (a) state the fraction of LRDs at the ceiling; (b) justify the ceiling physically, or replace it by a supply limit that acts on mass and luminosity together; (c) give the evidence table with no ceiling and with a consistent ceiling as main variants, for both engines; (d) rewrite Sections 5.3 and 7.2, the title and conclusion 3 according to the outcome; (e) redo the forecasts, whose posterior predictions inherit the ceiling.

### M2. The Eddington-limited result (ln B ≈ 10) is conditional on ε = 0.1 and is the least validated number in the paper

- Growth is fixed to an e-folding time of 50 Myr at ṁ = 1, that is, a radiative efficiency of 0.1. For ε = 0.057 (a non-rotating hole) the e-folding time at L = L_Edd is about 1.8 times shorter. To first order this is the same growth as your "≤ 2× Eddington" row, where ln B is only 3.4 (AGN) and 5.3 (envelope). The "decisive" preference is therefore a statement about ε and the Eddington limit together. Please repeat the capped fits with ε free over a physical range (for example 0.057–0.3) or at both ends, and qualify the abstract and conclusion 3.
- Section 4.1 says that a second set of random histories was run for the baselines. The Eddington-capped fits have one. In the capped case light seeds survive only through rare favourable histories, so sampling noise from 120 histories per mass could be largest here. I ran one repeat with a second set for the AGN engine (`lfmax=0`, `mseed=2`) and find ln B = 10.4 against your 10.6, which is reassuring. Please add such a repeat for all the capped fits to Table 2.
- None of the 18 mocks tests the capped case, although this is where a preference is claimed. Please add mocks for it (truth Population III and truth direct collapse).

### M3. The seed-density bound is presented as counting, but most of it comes from priors

- The only pure counting bound is n_seed ≥ n_LRD, about 10^-3.7 Mpc^-3 by your own number. The step from there to 10^-2.3, and to a posterior median of 10^-0.7, comes from the log-flat priors on f_duty (10^-2 to 1), f_LRD (10^-2.5 to 1) and p_seed. In your direct-collapse posterior samples I find a correlation of −0.84 to −0.96 between log n_seed and log(f_duty f_LRD). The bound is thus the prior on the visible fraction, reflected through the counts. "This follows from counting" (Section 5.4) and "whatever their accretion history" are too strong. Show how the bound moves with the lower limits of these priors, and give the bound as a function of f_duty f_LRD.
- The "rare" test uses 10^-6 < n_seed < 10^-4, entirely below n_LRD ≈ 2×10^-4. It is excluded almost by construction and tests nothing about published models. The interesting interval is 10^-4 to 10^-2. By reweighting your own nested samples, I find that restricting direct collapse to this interval costs only Δln Z = −2.6 (AGN) and −1.8 (envelope), and −1.2 and −1.3 with the Eddington cap. Densities of 10^-4 to 10^-2 are therefore not excluded by your own scale of evidence. Please run these fits.
- Section 5.4 should say that the preferred density, 10^-0.7 to 10^-0.9 Mpc^-3, is itself a problem. In the compilation of O'Brennan et al. (2025) almost all heavy-seed predictions lie at or below about 10^-2, with only the most optimistic near 10^-1. The baseline "direct collapse" model is an abundant heavy-seed model that few formation calculations support. The ln B values against Population III compare that model, not direct collapse as usually understood. Quote ln B under a formation-motivated density prior next to the baseline one. From the numbers above, the AGN value would change from +0.3 to about −2.3.
- Jeon et al. (2026) find that raising the critical Lyman–Werner flux hardly changes their LRD statistics, because LRDs sit in the most massive, biased halos. Your opposite conclusion must come from your low host masses (M4) and constant p_seed. Please discuss this directly.
- The title speaks of "the number of black hole seeds", but the bound is quoted only for direct collapse. Give the same numbers for the other two channels, or narrow the title.

### M4. The halo mass is not reproduced, and the choice of the measurement needs a defence

- "All channels reproduce the data" (abstract, Section 5.1, conclusion 1) is not correct for the host mass. Every model gives log M_h ≈ 9.4–10.1 against 11.06 ± 0.5 (the published error is about 0.35). From your posterior samples, the halo term contributes a median of −2.7, −2.4 and −5.2 to ln L for Population III, direct collapse and runaway (AGN), and −3.0, −2.6 and −5.4 (envelope), that is, a 2–3σ miss. This is a large part of a total best ln L of −7 to −10. Section 5.6 says so in part; the headline statements must agree with it.
- The baseline uses the value from Lin et al. (2026) for low-luminosity broad-line AGN, although an LRD-only measurement at the same redshift (Zhang et al.: 10.36) exists and removes the runaway penalty. For a paper about LRDs the natural baseline is the reverse. If you keep the present one, justify it.
- Clustering masses are effective masses defined through the bias. You compare them with the mean of log M_h of model LRDs. These differ for a broad mass distribution, and bias weighting raises the model value. Compute the abundance-weighted bias of model LRDs and convert it as the observers do.
- Section 5.6 states that growth starting above 10^10.5 M_sun, "beyond our prior", may be needed. If the data push towards a region the prior excludes, extend the prior (now M_on < 10^10.5) or show that the likelihood does not prefer it.

### M5. The noise threshold on ln B is not established

- "Noise alone shifts ln B by up to about 2" rests on six mocks fitted with all models, drawn from the posteriors of the real data and fitted with 150 live points. Six draws do not define a tail. Section 5.2 quotes runaway at −3.0 (envelope) as "positive" using this scale. Provide enough mocks to give the distribution of ln B under each hypothesis for at least the main pair (some tens; reduced settings are fine if you show that they agree with the full ones), then quote where the observed values fall.
- The coverage is 57 and 90 per cent for nominal 68 and 95. Truths drawn from the real-data posterior are not expected to give nominal coverage, as the caption of Figure 2 admits, so this neither validates nor invalidates the intervals. Draw truths from the prior (with a cut on detectability if needed), or state clearly what the test shows. If the under-coverage is real, the quoted errors should be widened.
- Direct collapse has a prior on p_seed of 5 dex, against 4 dex for the others, and a different upper limit. Report how ln B changes when these ranges change by 1 dex.

### M6. Selection, contamination and completeness are inconsistent between sections

- Your spectroscopic test finds a purity of 0.30–0.55 at 4.5 < z < 6.5 for colour cuts of the Greene/Kokorev type. The fits then limit f_cont to at most 0.3. At least the Kokorev variant should allow the contamination you measure.
- Rinaldi et al. state that they apply no global completeness correction, and their faintest bins turn over. The model uses one f_sel in 0.5–1 for all luminosities and redshifts. A luminosity-dependent incompleteness would be absorbed by M_on, μ and f_LRD. Please repeat the fits without the 42.75 bins, or with a separate completeness for them.
- The mass-function completeness C of Taylor et al. already includes line detectability averaged over 0.03 < f_Edd < 1. The model multiplies by C and also applies a cut at log L_5100 > 42.8, so part of the incompleteness is counted twice. In addition, most of your LRDs are super-Eddington, outside the range for which C was derived. Estimate the size of both effects.
- The luminosity functions and mass functions overlap in sky area and probably in objects. "We treat them as independent" needs at least an estimate of the shared fraction.

### M7. The model is not confronted with observed Eddington ratios

Taylor et al. compute L_bol = 5.4 L_5100 for the same z ≈ 8 broad-line sample that you fit, combine it with the virial masses, and report a completeness-corrected mean Eddington ratio of 0.08, with every object below 1. Your model predicts L_5100 and M_vir, so the same quantity can be computed without any choice of engine. I did this at z = 8 for model LRDs with log L_5100 > 42.8 and 6 < log M_vir < 8.5, with your scatters. The posterior median of the mean apparent ratio is 0.42–0.49 for all six baseline models, with about 10 per cent of objects above 1. That is 0.7–0.8 dex above the published value.

My calculation is approximate, in particular in how completeness is treated, but the gap is large. Fitting the luminosity function and the mass function separately does not constrain their joint distribution, which is where the disagreement appears. Please (a) carry out this comparison properly, ideally with the published objects in the (L_5100, M_vir) plane; (b) include it in the likelihood, or explain why it should be disregarded; and (c) discuss what it implies for the super-Eddington route on which the main conclusion rests. Section 6 calls accretion rates the most informative future measurement, yet an existing measurement is not used.

### M8. The z ≈ 9.5 shortfall and the forecast

All models lie 0.5–0.8 dex below the data at log L_5100 ≥ 43.75 in the highest redshift bin. The forecast that counts at z > 10 "add little" is derived from the same models at still higher redshift, with constant f_LRD and one common accretion law. A model that already underpredicts z ≈ 9.5 is a weak basis for a strong negative recommendation in the abstract. Allow f_LRD (or the accretion parameters) to evolve and show whether the shortfall disappears and the forecast survives, or restrict the claim. The forecast must also be redone after M1.

### M9. What is new

Urrutia et al. (2026) already conclude that fast growth erases the memory of the seed mass, that LRDs need common seeds, and that Lyman–Werner-only heavy seeds are excluded. Bhatt et al. (2026) already find degenerate light and heavy mass functions. Section 7.1 acknowledges this, but the title and abstract present the same statements as the result. In my view the new parts are the joint evidence comparison under two engines, the dependence of ln B on the accretion ceiling, and the forecast. The abstract and introduction should say so. Section 7.1 should also note that Jeon et al. themselves state that light seeds are not ruled out, because not every fast-accreting light seed has to become an LRD.

## Minor comments

1. Section 4.1: "the likelihood is a smooth function of the parameters". The code removes every halo with M_h < M_on on a grid of 26 masses (0.18 dex), so the likelihood has steps in M_on. Correct the text, and show convergence with a finer mass grid and more than 120 histories.
2. The code imposes a minimum of one progenitor site (`np.maximum(n_sites, 1)`). This is not in Section 3.1. Describe it and state its effect.
3. The emcee check has chains of only 12–24 autocorrelation times. The usual recommendation is at least 50. Run longer, or drop the claim to a consistency check.
4. The text gives log M_h ≈ 11.05 for Lin et al. in Section 2.3 and 11.06 elsewhere. The table value is 11.06.
5. Section 2.3: say that the Lin et al. mass is inferred by way of matched Hα emitters, and that their bias-based estimates differ. Discuss other LRD clustering results as well; Zhang et al. cite some with substantially higher masses.
6. Introduction: "between about 15 and 60 per cent of the same parent sample" is attributed to Rinaldi et al. I found "≲25 per cent" for the classic extreme cuts, but not this range. Give the table or figure, or correct it.
7. Section 5.2 gives runaway differences with changing sign conventions ("the difference becomes −1.3 (AGN) and 1.2 (envelope)"). State the ratio each time, as in Table 2.
8. Fractional counts in a Poisson likelihood: state the form used (gamma function) and check the result with integer counts per bin.
9. Section 5.3: the fraction of time above Eddington counts the steps in which the black hole sits at the ceiling and does not grow (see M1). Redefine it.
10. State the prior on the truncation of ṁ (10^1.5) in Table 1, since it bounds the "free accretion" case.
11. Table 2: add the maximum ln L and the sampler error of each entry, and the ln Z of the "rare seeds" runs, which now appear only in the text.
12. Figure 2(a): the row and column labels of the two engines are hard to match. Label each block directly. Figure 2(a) has only one mock per row; say so in the caption.
13. Figure 3: the lines of the three channels coincide and cannot be told apart. Add a panel with residuals or ratios.
14. Figure 6: explain the diamond in the legend, and add the LRD-only halo mass from Zhang et al.
15. Table 3: "(super-)Eddington light seeds overproduce" for Jeon et al. omits their caveat (see M9).
16. Conclusion 6 (colour selection) is a side result with 13 of 44 and 13 of 22 objects. Give the uncertainties, or move it out of the conclusions.
17. References: the first author of Roberts et al. (2026) is Donald A. Roberts, not Daniel. The .bib file contains nine entries that are never cited (Madau2014, Madau2026, Ma2026, Ma2026b, Pizzati2025, Setton2025, PacucciSchneider2026, Wang2026, LiuFan2026). Several are relevant: the sharp luminosity cutoff (Ma2026), the width–luminosity relation that questions virial masses (Wang2026) and the clustering argument (Pizzati2025). Cite them where they matter or remove them.
18. Data values were taken from arXiv versions. Check them against the journal versions where these exist, and say so.
19. Complete the placeholders (author, affiliation, funding, repository) before submission. The code archive needs a README that maps each table and figure to a script.
