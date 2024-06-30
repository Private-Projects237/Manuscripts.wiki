# Overview

The following page will be describing different statistical approaches used by published articles that investigated Go and No-Go trials performances behaviorally. This means performance on the trials.

- **Paper 1**: They used a two-way repeated measure ANOVA. The two factors were condition (control vs sleep deprivation) and task (emotional vs shape GnG). These factors were used to find differences in GnG reaction time, accuracy and even ERP differences (not the topic for this page). They actually used three two-way repeated measure ANOVAs. The same factors as mentioned but the dependent variable for each ANOVA were, go accuracy, no-go accuracy, and an averaged score of all trials. I think the latter means that from the 300 trials, performance on each trial was weighted the same no matter the trial type (Go or No-Go). Additionally they have a really good graph of what this data looks like in Figure 3. They are bar graphs that show accuracy for Go and No-Go trials, and Overall performance for baseline and sleep deprivation day. Additionally there is a bar graph for reaction time on the Go trials (Mangnuson et al., 2022).

![Screen Shot 2024-06-30 at 12 16 50 PM](https://github.com/Private-Projects237/Manuscripts/assets/81386436/1c6ba26b-d8a5-48aa-aa89-84c5ad4951bf)



- **Paper 2**: They used non-parametric tests. Non-parametrics tests (from my understanding of stats) are used when the data do not follow the typical assumptions needed in parametric statistics. A common example would be when the data do not look normally distributed. This is very useful since the GnG task (at least for the 'ONR' study) is very easy, thus most people perform very well on it which creates a negatively skewed distribution. They used the Friedman analysis of variance (ANOVA) to test for reaction time? It doesn't really saw how many factors were used but they looked for reaction time differences across different versions of the GnG. Thus we could do something similar considering we have different types of GnG conditions but idk if our sample size will allow it. It would be better to do it across testing days. This paper was much more focused with the EEG aspect than behavioral analysis/figures (Howells et al., 2012)


- **Paper 5**: This dissertation used a repeated measures ANCOVA to control for age and task version, with trial type (Go, No-go) as a *within subject factor*. This was used to test for behavioral (Accuracy and reaction time), and ERP measures. Their results showed that there was a main effect of trial type for both accuracy and reaction time (this doesn't make sense, there should be no reaction time for No-go trials). They literally wrote 'children were faster on No-go trials'. Idk what this means and don't feel like reading to figure it out. Maybe this was done to measure error or give more information about errors? (Rahman and Aishan, 2018).

- **Paper 6**: This study was interested in reaction times and hit rates for Go stimuli and false alarms for NoGo stimuli. They performed paired sample t-tests on these indicators (this means it is a repeated measures t-test). According to ChatGPT and providing my suspicions this is a parametric test, meaning that their data was normally distributed. This is a study that compared GnG performance before and after sleep deprivation. They used both a table and graphs to show the same information (Lian et al., 2023). Their results section for behavior is very short.

![Screen Shot 2024-06-30 at 1 26 58 PM](https://github.com/Private-Projects237/Manuscripts/assets/81386436/463c1a07-5250-4904-bc21-8892f1f5daa1)

- **Paper 7**: They used independent-samples t test for variables that followed the assumption of normality and the Mann-Whitney test for does that didn't. However the behavioral analysis was done for the SCR and not the emotional GnG (eGnG). Instead they only analyzed the ERPs from the eGnG. This also doesn't help us that much because we have three testing conditions. (Czekóová et al., 2022)


- **Paper 8**: For reaction time analysis, they excluded incorrect trials and reaction times that were too quick (less than 250 ms) or too slow (greater than 1,500 ms). They analyzed reaction time differences and percent error differences using separate ANOVAs with a 2 x 2 design. The first condition was task type (GnG vs 2C) and the second was trial type (High Freq vs Low Freq something). There are no graphs or tables showing behavioral performance. (Vergara-Martínez et al., 2020)


- **Paper 9**: Go trials were labeled as misses if they were not hit within 1 second. Conversely an incorrect No-Go trial is marked as an item being hit within this time range. They used the Wilcoxon signed-rank test to determine whether the within subject factor 'stimulus type' affect the percentage of missed Go trials, false reaction in No-go trials, averaged RT for correct trials, and averaged RT for incorrect No-go trials. (Yang et al., 2023) 


## References

Magnuson, J. R., Kang, H. J., Dalton, B. H., & McNeil, C. J. (2022). Neural effects of sleep deprivation on inhibitory control and emotion processing. Behavioural brain research, 426, 113845.

Howells, F. M., Stein, D. J., & Russell, V. A. (2012). Childhood trauma is associated with altered cortical arousal: insights from an EEG study. Frontiers in integrative neuroscience, 6, 120.

Rahman, A., & Aishah, S. (2018). Using EEG to examine inhibitory abilities in children: The effects of time pressure, physical activity, and emotion.

Lian, J., Xu, L., Song, T., Peng, Z., Gong, X., Chen, J., ... & Shao, Y. (2023). Decreased functional connectivity of brain networks in the alpha band after sleep deprivation is associated with decreased inhibitory control in Young male adults. International journal of environmental research and public health, 20(5), 4663.

Czekóová, K., Shaw, D. J., Lamoš, M., Špiláková, B. H., Salazar, M., Roman, R., & Brázdil, M. (2022). A high‐density EEG investigation into the neurocognitive mechanisms underlying differences between personality profiles in social information processing. Scandinavian Journal of Psychology, 63(5), 484-494.

Vergara-Martínez, M., Gomez, P., & Perea, M. (2020). Should I stay or should I go? An ERP analysis of two-choice versus go/no-go response procedures in lexical decision. Journal of Experimental Psychology: Learning, Memory, and Cognition, 46(11), 2034.

Yang, S., Enkhzaya, G., Zhu, B. H., Chen, J., Wang, Z. J., Kim, E. S., & Kim, N. Y. (2023). High-definition transcranial direct current stimulation in the right ventrolateral prefrontal cortex lengthens sustained attention in virtual reality. Bioengineering, 10(6), 721.
