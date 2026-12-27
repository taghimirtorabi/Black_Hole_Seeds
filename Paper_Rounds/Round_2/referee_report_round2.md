# Referee report, round 2

**Manuscript:** What Little Red Dot Demographics Can and Cannot Say about Black Hole Seeds (version 2)
**Recommendation:** minor revision

## Summary

The authors have rebuilt the analysis. The growth ceiling is now a supply limit tied to the halo, with three variants. Luminosity follows the realised growth. The halo mass is that of LRDs alone, the published objects and the empty bins enter the likelihood, and mock data calibrate the Bayes factors. The bounds on the seed density have been withdrawn, and the title and conclusions now say what the data can support.

I read the full text, the response letter and the code, and compared the stored fits with the tables. The code does what the text says, and the entries I checked in Table 2 (mass limit, no halo limit, Eddington limit) match the stored evidences.

The conclusions are now close to what the analysis supports. Two points still affect how the main results are stated (M1, M2). Neither needs a new model.

## Status of the round 1 comments

| Round 1 comment | Status |
|---|---|
| M1 ceiling | Resolved |
| M2 efficiency and Eddington cap | Resolved, except for the wording (M1 below) |
| M3 seed density prior | Resolved, one addition requested (minor 1) |
| M4 halo mass | Resolved |
| M5 noise threshold | Mock data added; not yet applied consistently (M1 below) |
| M6 selection | Resolved |
| M7 Eddington ratios | Resolved |
| M8 z ≈ 9.5 and forecast | Resolved |
| M9 novelty | Resolved |
| Minor 1–19 | Resolved, apart from the placeholders (minor 8) |

## Major comments

### M1. Apply the mock calibration consistently

Section 4.3 shows that under the Eddington limit ln B for direct collapse over Population III reaches 8.7 (AGN) and 7.5 (envelope) when light seeds are true, and concludes that "values below about 9 are therefore no proof of heavy seeds". Several statements do not follow this rule:

- Section 5.4: "The preference for direct collapse under the Eddington limit thus holds at every efficiency for the envelope engine." At ε = 0.057 the value is 7.2, below the mock maximum of 7.5. Conclusion 4 says so correctly.
- Section 5.4: "For dusty AGN it is decisive only if ε ≳ 0.1." At ε = 0.1 the value is 9.4, which the same section calls marginal.
- Section 5.4: for envelopes "the preference survives at a few times the Eddington rate". The values are 7.2 (twice) and 4.8 (four times). No mock data were made for these caps, and both lie below the maximum found at the Eddington limit.

The maximum of 15 mocks is also a poor threshold. It grows with the number of mocks, and exceeding it shows only a probability below about 1/16. The stored mocks allow a better statement. For the AGN engine I find a mean and standard deviation of 3.4 and 4.3 if Population III is true, and 8.2 and 4.2 if direct collapse is true (five mocks). In a Gaussian approximation the observed 9.4 is then only about three times more likely under direct collapse. For the envelope engine the light-seed mocks have a median of 2.4 and a scatter of 1.9, so 11.7 is far outside them.

Please (a) correct the three statements, (b) quote the position of each observed value in both mock distributions, not only the maximum, and (c) either make mocks for ε = 0.057 and the caps at two and four times Eddington, or say that these values are uncalibrated. Please also say that the mocks used 80 live points and short walks whereas the real fits used 200 and long walks, and how much this could shift the comparison. The text puts the effect of short walks at up to 1.6 in ln Z under these limits.

### M2. The result without a halo limit assumes that the LRD fraction does not depend on luminosity

The preference for direct collapse with envelopes and no halo limit (ln B = 9.9) rests on the empty bins; without them it is 2.1. The empty bins say that there are no *LRDs* above the last bin. They constrain black holes only if f_LRD is the same for bright and faint, or heavy and light, active black holes. That is not obvious. Ma et al. (2026) find that LRDs disappear above about 2.5 × 10^44 erg/s while quasars continue to higher luminosity.

I tested this with the authors' code. I multiplied the LRD weight by 1/[1 + (L_5100/L_c)^2], with log L_c uniform in 44–47 (envelope engine, no halo limit, 150 live points, walks of 50 steps):

| | ln Z Pop III | ln Z direct collapse | ln B |
|---|---|---|---|
| Constant f_LRD (Table 2) | −40.2 | −30.3 | 9.9 |
| f_LRD falling above L_c | −32.0 | −28.6 | 3.4 |

So a declining fraction removes most of the preference. There is, however, a good argument on the authors' side. In that Population III fit the active black holes with log L_5100 > 45 at z = 5.5 that are hidden from the LRD count have a density of order 10^-3 Mpc^-3 or more. Quasars of that luminosity are rarer by several orders of magnitude: Ma et al. find about 3 × 10^-8 Mpc^-3 mag^-1 for LRDs near M_5100 = −24, and quasars roughly ten times more abundant. The escape route therefore appears closed unless such black holes are also missing from quasar samples.

Please state the assumption where the empty-bin terms are introduced, and add this comparison with the quasar luminosity function, so that the result rests on the absence of luminous active black holes of any kind and not on a property of the LRD label. The abstract should also say that the preference without a halo limit comes from the absence of LRDs beyond the published bins, as conclusion 3 already does.

## Minor comments

1. In the baseline direct-collapse fit with the AGN engine, 55 per cent of the posterior has log p_seed > −1.3, within 0.3 dex of the upper edge of the prior (23 per cent for envelopes). The response letter reports the effect of raising that edge, but the manuscript does not. Add one sentence with the numbers.
2. Section 3.4 announces a "free" engine, and Table 1 lists its priors, but no result appears in the text or tables. The stored fits give ln Z of −31.9, −31.8 and −32.0 for Population III, direct collapse and runaway collisions. Report them; they support the main conclusion. Otherwise remove the engine.
3. Some rows marked *c* have missed the best solution. With ε free, the direct-collapse AGN fit reaches ln L_max = −16.7, although the fits at fixed ε = 0.057 and 0.1, which lie inside that prior range, reach −12.9 and −15.0. The same holds for Population III (−19.5 against −17.4 and −16.7). Repeat the ε-free row with long walks, since Section 5.4 draws a conclusion from it, or do not use it as support.
4. The key result without a halo limit is given for one halo sample only. I repeated it with a second one (`mseed=2`, 150 live points, walks of 50 steps) and find ln B = 10.8 for envelopes and 1.6 for dusty AGN, against 9.9 and 1.1 in Table 2. The result is stable; please add your own second sample to Table 2, as you did for the Eddington limit.
5. Section 2.4: Zhuang et al. (2026) themselves regard the halo mass above 10^12 M_sun as incompatible with the abundance of LRDs, and attribute it to extrapolating small-scale clustering. Say this when quoting the value.
6. Wording: "which we fit in this version" (Section 5.1) refers to the review history and should go. Wang (2026) has a single author, so "these authors find" (Section 7.4) should be changed.
7. `KassRaftery1995` is in the bibliography file but is never cited.
8. Complete the remaining placeholders (author details, funding, repository) before publication.

## Closing remark

I do not need to see new physics or further variants. If M1 and M2 are addressed in the text, with either the extra mocks or a clear statement that those values are uncalibrated, I expect to recommend acceptance.
