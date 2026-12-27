# Referee report, round 3

**Manuscript:** What Little Red Dot Demographics Can and Cannot Say about Black Hole Seeds (version 3)
**Recommendation:** accept

I have no further major comments, and no further review is needed. One small correction and the known placeholders can be handled when the final files are prepared.

## Assessment of the revision

I read the changes, the response letter and the new code, and recomputed the main new numbers from the stored fits.

**M1, calibration with mock data: resolved.** The authors made 190 new mock fits: 180 for three further cases, and ten that enlarge the direct-collapse set at the Eddington limit. From the stored files I reproduce the ln B values, medians, extremes and density ratios R of Table 2 for all eight accretion-limited cases (for example R = 2.9 for dusty AGN at the Eddington limit, and 44 for envelopes at ε = 0.057). The text now follows the table: the preference is clear for envelopes and inconclusive for dusty AGN. The different sampler settings are stated and tested. The new mocks also show that my use of the maximum from the Eddington limit for the other cases was too strict for envelopes, and the authors are right to keep a preference there.

**M2, the LRD fraction at high luminosity: resolved.** The assumption is stated where the empty bins are introduced, and tested for all channels and both engines. The code applies the declining fraction to LRDs only and the quasar limit to all active black holes, as described. My own integration of the Niida et al. (2020) luminosity function gives 10^-6.8 Mpc^-3, in agreement with the text. The abstract, Section 5.2 and conclusion 3 give both values (9.9 for a constant fraction, 4.1 with a declining fraction and the quasar limit) and call the second preference moderate. This is a fair account.

**Minor comments 1–7: resolved.** The second halo sample (10.0 and 1.6) agrees with my own (10.8 and 1.6). The repeated fits with free ε no longer miss the better solutions. The new reference is correct, and all citations and cross-references resolve.

## Correction for the final version

1. Section 5.2 says that ln B "lies between 2.9 and 4.6 over Population III for allowances of 1 to 100". The value for an allowance of 100 comes from reweighting with an effective sample size of only 14 for Population III and 48 for direct collapse (`quasar.json`). Section 4.2 accepts reweighting only above 100. The values for allowances of 1 and 3 are well sampled (above 400). Either limit the statement to allowances of 1 to 10, where the range is 4.1 to 4.6, or run the two fits for 100 directly. No conclusion depends on this.
2. Complete the author details, funding statement and repository, as the authors plan.

## Closing remark

The paper now says clearly what present LRD demographics can and cannot show, and the conditions attached to each result are visible in the abstract and conclusions. I recommend acceptance.
