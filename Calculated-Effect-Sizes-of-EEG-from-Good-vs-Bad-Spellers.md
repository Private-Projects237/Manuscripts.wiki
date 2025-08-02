# Overview
Here we will cite the specific sentence that reports a significant difference, one that we reported in the paper and here we will keep track of effect sizes in case we need to reference it later.

**The code to calculate these effect sizes is present in 'Intro Effect Sizes Calculation.Rmd', which is available in the MegaGrant Repository in Analyses.** (well most of it is- some if this was done prior to creating this script).

For a quick reminder on how to calculate partial eta squared, the most common effect size to report for these types of studies, please visit: [Converting test statistics to partial eta squared from ANOVA](https://github.com/Private-Projects237/Statistics/wiki/Converting-test-statistics-to-partial-eta-square-from-ANOVA)


### Barriga-Paulino et al. (2011)
- "Using SPSS 14.0, a mixed-model ANOVA was applied to
the logarithm of the PSD of absolute and relative powers
to compare the children and young adults groups. The
**inter-subject** factor was the variable **age group** with two
levels: children and young adults. The **within-subjects** factors
were the **bands** (four levels: delta, theta, alpha, and beta)
and the **regions** (three levels: anterior, central, and posterior).
P values were computed using Greenhouse-Geisser correction.
A mixed-design ANOVA was also used for each frequency
band."
- Summary: There are **three factors** used for the mixed ANOVA model (for each frequency band)
    - Between Subjects: Age Group (2 levels: children, adults)
    - Within Subjects: Bands (4 levels: delta, theta, alpha, beta)
    - Within Subjects: Regions (3 levels: anterior, central, posterior)

Results:


| Quote from the paper on F statistic | Notes | Partial Eta-Squared |
|-------------------------------------|-------|---------------------|
| "the children showed a significantly **higher spectral power** than the young adults, F(1, 46) = 63.624, p < .001." | Abs | .58   |
|"In the absolute PSD data, the **delta band** was significantly  different in the comparison among groups, F(1, 46) = 267.326, p < .001|  Abs  |  .85   |
|"For the **theta band**, there were statistically significant differences between the two groups, F(1, 46) = 65.126, p < .001" (Children had more theta) |  Abs  |  .59   |
| "The ANOVA showed statistically significant differences between age groups for the absolute PSD **alpha**, F(1, 46) = 14.204, p < .001 and **beta**, F(1, 46) = 33.668, p < .001." | Abs   | .24 & .42 | 
| "For the relative PSD, there were statistically significant differences between the groups in the **delta band**, F(1, 46) = 4.086, p < .049. Children showed more spectral power than young adults"  | Rel |  .08 |
|  "For the **theta band** there were statistically significant differences in Group x Regions, F(1.629, 74.911) = 6.069, p < .006. Children presented more spectral power in central and posterior regions in comparison with the young adults" | Rel |  NA |
| "The **alpha band** did not show any statistically significant effect." | Rel | NA |
| "For the **beta band**, there was a significantly higher spectral power in young adults than in children, F(1, 46) = 20.853, p < .001." | Rel |  .31  |

| Code Output |
|-------------|
| ![Screenshot 2025-04-21 at 2 41 37 PM](https://github.com/user-attachments/assets/3898dce2-f7f2-433b-90a7-5ef94372b850) |


### (Gasser et al., 1988)
- This study used a 'polynomial regression' to investigate how power at difference frequency bands and topographical locations changes by age. Tables are produced with the coefficient of determination for each frequency band (delta, theta, alpha1, alpha2, beta1, beta2) and electrode (F4, C4, C2, P2, O2) combination for both absolute power and relative power. Based on this, we can report the coefficient of determination, which represents the variance in the outcome explained by age (age is the predictor). Here is an example of the table for absolute power- I think these are coefficient of determination and **not** semi partial coefficient of determination because each cell represents the output of one model!

| Coefficients of Determination Representing Variance Explained by Age for Absolute Power |
|-----------------------------------------------------------------------------------------|
| ![Screenshot 2025-04-21 at 3 29 42 PM](https://github.com/user-attachments/assets/ca658bcb-ae85-4247-843d-72fc57a9fea6) |

- In the manuscript, we referenced the r^2 by using ranges.

### (Cragg et al., 2011)

- They used "partial least squares analysis (PLS)" to investigate power changes across time. 
- Unfortunately, they did not report anything except for p-values, thus obtaining effect sizes for the analyses of interest was not possible. 

| Reporting on p-values |
|-----------------------|
| ![Screenshot 2025-04-21 at 4 14 39 PM](https://github.com/user-attachments/assets/d52e8877-596c-4330-9c78-e7c8bd789f44) |

### (Somsen et al., 1997)
- This was a study using 142 children (5-13 years) 
- "Age effects were tested with repeated measures ANOVA’s (BMDP4V). For the
between subject and repeated measures tests the Huynh-Feldt corrected probability
of the F-statistic is reported. Post-hoc age contrasts and simple effect F-tests to
assess year by year changes were carried out as well. F-statistics were considered
significant at P < 0.01."
- "Next maturation was analysed in the four broad bands: Delta, Theta, Alpha and
Beta. Two Age (8) x Channel (15) x Frequency band (4) ANOVA’s were
conducted; one for the Eyes Open and one for Eyes Closed condition"

This study produces an ANOVA table but does not show the statistics of the follow-up tests.

| Table 1 ANOVA |
|---------------|
| ![Screenshot 2025-04-21 at 4 52 34 PM](https://github.com/user-attachments/assets/48af775c-0e08-42bf-b247-65fea0535e10) |

To save time write stuff out, I will just post snip shots of the code indicating partial eta-squared for each main effect/interaction:

**While suspicious, according to Grok it is okay to have several lager partial eta squared values within the same model, I think this is in contrast to generalized eta squared**.
| Absolute Power | Relative Power |
|----------------|----------------|
| ![Screenshot 2025-04-21 at 5 33 34 PM](https://github.com/user-attachments/assets/75351151-0bf1-42b6-bfc3-34e22d6b703c) | <img width="540" height="307" alt="Screenshot 2025-07-22 at 6 16 09 PM" src="https://github.com/user-attachments/assets/bb3b470e-3a40-49ca-96f1-c3a3fb21ec24" />|


### (Soroko et al., 2014)

There are no effect sizes to report- the authors took 15 children and grouped them into four groups based on their EEG signature. They then ran regressions on their rsEEG activity across time (8 - 17 years of age), afterwards they reported which 1 Hz long frequency bands (like instead of averaging this info into alpha frequency band, they report on a small subsection of it) increased or decreased in what channels for each of the four groups. There are no means, no standard deviations, no beta regression coefficients, just information about whether a frequency band snippet significantly increased or decreased.  

Only analyzed rsEEG as absolute power. 

| Table 2|
|--------| 
| <img width="860" height="608" alt="Screenshot 2025-07-22 at 7 06 56 PM" src="https://github.com/user-attachments/assets/aa223c6f-074d-49f6-ae81-09a7fca8706f" /> |

The arrows here indicate if power significantly increased or decreased as subjects got older. 

| Figure 6|
|---------|
| <img width="851" height="558" alt="Screenshot 2025-07-22 at 7 07 44 PM" src="https://github.com/user-attachments/assets/a58f9cb0-7fc9-4ce7-b23f-a5e5fdce1539" /> |


### (Harmony et al., 1990)

No effect sizes where able to be calculated because no means, standard deviations were presented nor test statistics with the effect/error degrees of freedom.

| Example for Reporting Results (only p-values) |
|-----------------------------------------------|
| <img width="895" height="445" alt="Screenshot 2025-07-22 at 9 13 38 PM" src="https://github.com/user-attachments/assets/2a10fe1e-e1a1-460c-abc2-459c10bd9730" /> |

### (Harmony et al., 1995)

No effect sizes where able to be calculated because no means, standard deviations were presented nor test statistics with the effect/error degrees of freedom. They mention in the papers that the means are present in graphs, which is true, but without knowing the standard deviations nothing can calculated.

| Example of Reporting Results (only p-values) |
|----------------------------------------------|
| <img width="626" height="635" alt="Screenshot 2025-07-22 at 9 17 29 PM" src="https://github.com/user-attachments/assets/1e1aa618-ea2a-476a-af8b-aa7ca1402369" /> |

### Pinkerton et al., 1989

No effect sizes where able to be calculated because no means, standard deviations were presented nor test statistics with the effect/error degrees of freedom. 

| Example of Reporting Results (only p-values) |
|----------------------------------------------|
| <img width="769" height="621" alt="Screenshot 2025-07-22 at 9 21 46 PM" src="https://github.com/user-attachments/assets/e0095509-ca4f-44f6-83bd-ff1fb28d9c3d" /> |

### (Colon et al., 1979)

We technically could calculate effect sizes for this, Cohen's d, but it would be an abysmal amount of work- we would have to average across these variables, but first all of this information would need to be typed into R- maybe with AI we can knock this in a couple of hours but right now we will keep it in a purgatory state. 

| Means and SD for Power for Three Ages |
|---------------------------------------|
| <img width="1210" height="543" alt="Screenshot 2025-07-22 at 9 31 35 PM" src="https://github.com/user-attachments/assets/39968ac1-52cc-4b5e-ab1f-dd3dc6b7955d" /> |


### (Sklar et al., 1972)

They do report F statistics with the degrees of freedom but it is very difficult to determine exactly what the frequency band is that is being measured- so it is not helpful. My findings from this paper are more related to the plot they showed plus what was verbally written in the manuscripts. P-values are not even presented at all in the manuscript!

| rsEEG differences between dyslexic and ctrls | Confusing stats tables |
|----------------------------------------------|------------------------|
| <img width="478" height="574" alt="Screenshot 2025-07-22 at 9 43 41 PM" src="https://github.com/user-attachments/assets/f86e1501-d455-46ab-9c35-aef9ea8c1260" /> | <img width="597" height="518" alt="Screenshot 2025-07-22 at 9 44 34 PM" src="https://github.com/user-attachments/assets/d975126e-4824-48bc-83c9-bf0a1761b387" /> |

### (Fein et al., 1986)

They do report F statistics but not directly the effect and error degrees of freedom. However, with information on the analyses that were done, we can kinda figure this out. 

These factors were used for each frequency band separately and it looks like all for Cz. These predictors were modeled by a repeated measures ANOVA. 

There were essentially two cohorts- so these analyses were done essentially at two different time points with two different cohorts, both being made up of children with and without dyslexia:

- **Cohort 1**: 32 controls; 29 dyslexics (total = 61)
- **Cohort 2**: 20 controls; 21 dyslexics (total = 41)

The Df below were calculated with the help from Grok. 

| Factor | Levels | Cohort 1 Df Effect | Cohort 1 Df Error | Cohort 2 Df Effect | Cohort 2 Df Error |
|--------|--------|--------------------|-------------------|--------------------|-------------------|
| Group | Ctrs vs Dyslexics   |   1  |   59 |  1 |  39  |
| Condition | EO vs EC |  1 |  59  |  1 |  39  | 
| Topo1 | temp vs cen vs parie |  2   | 118   |  2  |  78  |
| Top2 | left vs right |  1   |  59  |  1 |  39  |

^ Again, there is no main effect of frequency band because they ran this model on each frequency band as an outcome. 

Main effects reported + calculated partial eta squared
- **alpha**: lower in dyslexics than controls (cohort 1); F = 6.30, df_effect = 1, df_error = 59; eta_s = 0.10
- **alpha**: similar between groups (cohort2); F = 0.21, df_effect = 1, df_error = 39; eta_s = 0.01

### (Arns et al., 2007)

The following differences between the two groups were found: 
- Delta: increased Delta power for the dyslexia group at Fp1 (F = 6.315, df = 1, 33, p = 0.017), 
    - Fp2 (F = 4.861, df = 1, 34, p = 0.034), 
    - F7 (F = 4.806, df = 1, 34, p = 0.035) and 
    - T6 (F = 6.193, df = 1, 35, p = 0.018)."
- "Theta: increased Theta at Fp1 (F = 11.072, df = 1, 33, p = 0.002), 
    - Fp2 (F = 5.074, df = 1, 34, p = 0.031) and 
    - F7 (F = 8.267, df = 1, 34, p = 0.007). 
- Beta 1: increased beta-1 at F7 (F = 4.450, df = 1, 34, p = 0.042)."

With this information, we were able to calculate partial eta squared for the following:
- delta eta_s: 0.13, 0.12, 0.15;
- theta eta_s: 0.13, 0.20
- beta eta_s: 0.12  

### (Maxwell et al., 1974)

They used **Fisher's sign test** to control for the repeated nature of the data. The issue is that this provides p-values, but no other statistics that can be used to calculate an effect size. 

| Results displayed as a Plot | Analysis Used |
|-----------------------------|---------------|
|<img width="681" height="606" alt="Screenshot 2025-08-02 at 5 47 10 PM" src="https://github.com/user-attachments/assets/d1ab7cf7-230b-4857-86f5-f644b59e4f75" /> | <img width="461" height="427" alt="Screenshot 2025-08-02 at 5 47 50 PM" src="https://github.com/user-attachments/assets/51a9cfb5-2b9d-4d3f-abab-6e3de284ae14" /> |


### (Rumsey et al., 1989)

Group differences (dyslexic vs matched control men) was analyzed by using MANOVA. Groups was the between-subject factor while state (rest vs. task) and side were within-subject factors. Basically, mean power for the different frequency bands was the outcome, that's why MANOVA was used since the model considers power as multiple outcomes- therefore there is no factor of frequency band introduced into the model and power differences across frequency band cannot be reliably tested!


We technically can calculate effect sizes but it would only be for alpha at three different regions. Idk if it's worth the hassel, especially since there were null results for all the frequency bands. All other reported results are just p-values. 

| EEG Results as P values | Alpha Mean and SD Between Groups |
|-------------------------|----------------------------------|
| <img width="771" height="390" alt="Screenshot 2025-08-02 at 6 23 00 PM" src="https://github.com/user-attachments/assets/f7f46c2c-7254-4854-a086-12af7f0ef940" /> | <img width="523" height="585" alt="Screenshot 2025-08-02 at 6 23 25 PM" src="https://github.com/user-attachments/assets/4acf9883-5a0c-4f0b-82ea-6b04654e28b5" /> |

