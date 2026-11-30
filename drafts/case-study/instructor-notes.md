# Instructor notes — November 30

Core: sections 1–9 and 11; section 10 optional. 50-minute pacing: 0–8 import and sample; 8–18 outcome and group comparisons; 18–25 gender by education; 25–35 models; 35–45 interaction and predictions; 45–50 save and discuss. If short on time, treat ANOVA and the race interaction as optional. Do not rush the interpretation.

Expected results (OpenIntro acs12 CSV, same sample restriction as guide): 787 observations. Women n=347, average $31,435; men n=440, average $59,698. Race counts: white 619, black 75, asian 39, other 54. Race group means $48,157, $30,353, $86,406, $31,844 respectively. Be cautious about small groups and skew.

Gender coefficient: m1 $28,263; m2 $20,037; m3 $18,900. The coefficient is an adjusted difference, not a causal estimate. In default R alphabetical treatment coding, education reference is college; race reference is asian; gender reference is female. The predicted comparisons do not depend on these reference categories.

Observed means by education:
- hs or lower: women $22,015, men $39,397
- college: women $37,307, men $71,153
- grad: women $66,182, men $135,417

m4 vs m3: F(2,776) = 9.48, p < .001. Adjusted male-minus-female dollar gaps: $9,634 (hs or lower), $23,173 (college), $56,768 (grad). At age 40, 40 hours and white race category, predicted women/men: $28,717/$38,351; $40,906/$64,079; $66,284/$123,052 respectively. This is the main finding, on the dollar scale. It does not automatically mean the relative gap increases, or that education causes the gap to increase.

Optional m5 vs m3: F(3,775) = 2.65, p approx .048 (ordinary OLS assumptions). Asian women n=12, Asian men n=27. Avoid firm claims about racial differences in gender gaps. The model estimates a near-zero adjusted Black gender gap but this does not establish equality. Inspect uncertainty and discuss small groups.

Wednesday: use the saved plots to build an actual poster. Preserve the student-facing work as an analysis, not a list of answers.
