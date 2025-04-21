# Overview
Here we will cite the specific sentence that reports a significant difference, one that we reported in the paper and here we will keep track of effect sizes in case we need to reference it later.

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

| Absolute Power | Relative Power |
|----------------|----------------|
| ![Screenshot 2025-04-21 at 5 33 34 PM](https://github.com/user-attachments/assets/75351151-0bf1-42b6-bfc3-34e22d6b703c) | ![Screenshot 2025-04-21 at 5 33 52 PM](https://github.com/user-attachments/assets/2d5722a2-c896-40fb-bdda-c7f1e0ef56e7) |

**Code to recreate the output**
```
anova_table_sep <- data.frame(
  Effect = c("Age", "Channel", "Age * Channel", "Band", "Age * Band", "Channel * Band", "Age * Channel * Band"),
  
  # Absolute Power EO
  Abs_EO_F = c(9.66, 314.77, 0, 2656.91, 4.28, 175.89, 2.19),
  Abs_EO_df1 = c(7, 5, 35, 3, 19, 12, 84),
  Abs_EO_df2 = c(131, 656, 656, 348, 348, 1575, 1575),
  
  # Absolute Power EC
  Abs_EC_F = c(5.04, 555.54, 1.00, 2981.83, 8.33, 216.89, 2.50),
  Abs_EC_df1 = c(7, 4, 26, 3, 19, 12, 85),
  Abs_EC_df2 = c(134, 504, 504, 369, 369, 1630, 1630),
  
  # Relative Power EO
  Rel_EO_F = c(9.93, 132.82, 2.79, 586.92, 3.83, 143.98, 2.04),
  Rel_EO_df1 = c(7, 5, 37, 3, 18, 13, 89),
  Rel_EO_df2 = c(131, 684, 684, 340, 340, 1657, 1657),
  
  # Relative Power EC
  Rel_EC_F = c(10.35, 63.22, 4.01, 765.20, 8.23, 219.71, 2.84),
  Rel_EC_df1 = c(7, 5, 34, 6, 18, 10, 73),
  Rel_EC_df2 = c(134, 641, 641, 347, 347, 1401, 1401)
)

data_list <- list(Abs_EO = select(anova_table_sep, Effect, Abs_EO_F:Abs_EO_df2),
                  Abs_EC = select(anova_table_sep, Effect, Abs_EC_F:Abs_EC_df2),
                  Rel_EO = select(anova_table_sep, Effect, Rel_EO_F:Rel_EO_df2),
                  Rel_EO = select(anova_table_sep, Effect, Rel_EC_F:Rel_EC_df2))

# Custom function
Partial_eta_s_from_f_and_df <- function(f_stat, df_effect, df_error){
  (f_stat * df_effect)/(f_stat * df_effect + df_error)
}

# Create a list to store new dataset
data_list2 <- list()

# run a for loop to produce the eta square for each row in each dataset
for(ii in 1:length(data_list)) {
  
  # Extract current dataset
  current_df <- data_list[[ii]]
  
  # Calculate partial eta squared
  current_df$eta_squared <- mapply(Partial_eta_s_from_f_and_df, 
                                   f_stat = current_df[,2], 
                                   df_effect = current_df[,3], 
                                   df_error = current_df[,4]) %>% round(3)
  
  # Save dataset
  data_list2[[ii]] <- current_df
}
  

# Print out the tables
data_list2
```
 
