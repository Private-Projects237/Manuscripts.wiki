## How do people pick the GnG EEG recordings that make it into the analysis

- The cleaning process included a 4th order Butterworth bandpass filter (0.5-30Hz). They did not do segmentation rejection but instead bad segment identification and interpolation. Bad segments are segments that include significant muscle movements, eye movements and eye blinks (Magnuson et al., 2022). They excluded participants if they had more than 25% or their EEG data removed from contaminates. 

- A study on 53 subjects (~ 27 years old) in South Africa. There were 5 GNG conditions, for a total of 200 trials. Each condition had 40 trials, 20 were Go trials and 20 were No-Go trials. EEG segments (did not use the word segment they used the words 'individual ERPs') that contained more than 100 microVolts or less than -100 microVolts were rejected (Howells et al., 2012). Did not specify a number of segments were needed to create ERPs.


- A paper by Kirmizi-Alsan and colleagues (2006) lookinh at GnG ERPs do not have a methods section.. lol. It has been cited 305 times.


- A GnG task with 300 trials was presented. The ratio is tricky because each No-Go trials was followed either by 1, 3, or 5 Go trials. Sometimes this was bumped up to 7 Go trials. They removed eye blinks using ICA. Muscle artifacts were detected visually and deleted manually. There is not data greater than 100 microVolts or smaller than -100 microVolts. They obtained 220+/-20 artifact free trials per subject for FC and SC conditions (Zamorano et al., 2014). I think this means the lowest number of allowed trials is 200, which is a threshold of 67% of the data remaining. They mentioned nothing about how many of those trials were Go or No-Go. 

- A GnG task with 176 test trials (132 Go and 44 No-Go). Thus the percentage of Go trials is 75% and No-Go is 25%. These were divided into four blocks of 44 trials. Segments that had more than 200 microVolts (positive or negative) were removed. They kept all recordings that had at minimum 10 artifact-free trials in each trial type. Keep in mind this was data from 58 children around 5 or 8 years old, maybe younger. A caveat is that this paper looks to be a dissertation and has not been cited once (Rahman & Aishah, 2018). I think maybe it is not cited because it does not say 10 artifact free trials for each condition ... it just says overall. This means participants with 20/176 = ~11% of segments remaining made it into the analysis.

- Two GnG conditions were given to 25 males (18-24 yrs old). Each condition contained 200 trials (both had 113 Go trials and 87 No-Go trials ~ 33% No-Go trials). Remove all segments that were more than 100 +/- microVolts. There is no mention of any subjects being removed from the study for having too many segments rejected. It is almost like they had really good data or decided to keep everyone no matter how many data was rejected (Lian et al., 2023)


- This study used a GnG paradigm on 65 students (~22.8 years). It was an 'emotional' GnG comprised of 6 blocks of 40 trials (total = 240). GO trials occurred 70% (n=28; 28 * 6 = 168) of the time. It seems their threshold for removing subjects from analysis is if they were missing more than 10% of trials. However, they failed to specify what microVoltage was used to flag for noisy segments (Czekóová et al., 2022). 

- This study used a lexical decision GnG task. There were two experimental blocks and the whole experiment contains 320 experimental trials (160 word and 160 nonword). So I am assuming a 50/50 GnG. Segments with more than 100 microVolts or less than -100 microVolts were removed. The average rejection rate was 9.2%. However, at least 30 trials were included for each condition before the averaged the data to make ERPs (Vergara-Martíne et al., 2020). 

- This is a dissertation chapter looking at GnG during sleep deprivation. They had 12 female participants (~ mean age 22.8). The GnG had 300 trials with 20% of them being No-Go. This was a No-Go using angry faces. Segments with a z-value greater than 4 were discarded and replaced by cubic interpolation between segments. Notice this is the same guy that did the exact same thing in that other GnG paper (Magnuson, 2023). 

## How do people pick the GnG EEG recordings that make it into the analysis (Virtual Reality)

- This study used a VR GnG paradigm on 10 adults (mean age 24.3)!!!! Their task contained 400 trials and the Go to No-Go ratio is 3:7. They mention removing noisy epochs but do not say how many were removed nor what the microVolt threshold was to determine this (Yang et al., 2023).  



## What types of neurophysiological analysis are done with the GnG data? ERPs?

- Looked for N2 and P3 components in the Cz electrode. The latency windows to calculate for mean amplitudes for N2 were 200-300 ms and the P3 was 300-600 ms (according to ChatGPT, this means taking all values in this range and averaging them into one value). Describe the number of correct go trials +/- some trials same with the No-Go. They do this for two testing days (baseline vs sleep deprivation). They did a paired t-test to assess the effects of sleep in the amplitude difference between go and no-go trials. They used a two-way repeated measures ANOVA, with condition (control vs sleep deprivation) and task (emotional vs shape) as within subject factors, to assess GnG reaction time, accuracy, and ERP difference (Difference between go and no-go trials). For behavioral analysis, they did three separate two-way repeated measures ANOVA; one for Go trials; one for No-Go trials; and one for the averaged score of all trials. I think these behavioral two-way repeated measures ANOVA used the same factors for the GnG ERP difference (Magnuson et al., 2022). 

- Used repeated measures ANOVA on amplitudes and latencies for N2, P2, and P300...

- They used a time window of 310 to 610 ms to calculate the P3. They checked their outcome variable and it was normally distributed so they did not use any transformations. Used a repeated measures ANCOVA controlling for age and task version, with trial type (Go, No-goO as within subject factor. 


## References

Magnuson, J. R., Kang, H. J., Dalton, B. H., & McNeil, C. J. (2022). Neural effects of sleep deprivation on inhibitory control and emotion processing. Behavioural brain research, 426, 113845.

Howells, F. M., Stein, D. J., & Russell, V. A. (2012). Childhood trauma is associated with altered cortical arousal: insights from an EEG study. Frontiers in integrative neuroscience, 6, 120.

Kirmizi-Alsan, E., Bayraktaroglu, Z., Gurvit, H., Keskin, Y. H., Emre, M., & Demiralp, T. (2006). Comparative analysis of event-related potentials during Go/NoGo and CPT: decomposition of electrophysiological markers of response inhibition and sustained attention. Brain research, 1104(1), 114-128.

Zamorano, F., Billeke, P., Hurtado, J. M., López, V., Carrasco, X., Ossandón, T., & Aboitiz, F. (2014). Temporal constraints of behavioral inhibition: relevance of inter-stimulus interval in a Go-Nogo task. PloS one, 9(1), e87232.


Rahman, A., & Aishah, S. (2018). Using EEG to examine inhibitory abilities in children: The effects of time pressure, physical activity, and emotion.


Lian, J., Xu, L., Song, T., Peng, Z., Gong, X., Chen, J., ... & Shao, Y. (2023). Decreased functional connectivity of brain networks in the alpha band after sleep deprivation is associated with decreased inhibitory control in Young male adults. International journal of environmental research and public health, 20(5), 4663.


Czekóová, K., Shaw, D. J., Lamoš, M., Špiláková, B. H., Salazar, M., Roman, R., & Brázdil, M. (2022). A high‐density EEG investigation into the neurocognitive mechanisms underlying differences between personality profiles in social information processing. Scandinavian Journal of Psychology, 63(5), 484-494.


Vergara-Martínez, M., Gomez, P., & Perea, M. (2020). Should I stay or should I go? An ERP analysis of two-choice versus go/no-go response procedures in lexical decision. Journal of Experimental Psychology: Learning, Memory, and Cognition, 46(11), 2034.


Yang, S., Enkhzaya, G., Zhu, B. H., Chen, J., Wang, Z. J., Kim, E. S., & Kim, N. Y. (2023). High-definition transcranial direct current stimulation in the right ventrolateral prefrontal cortex lengthens sustained attention in virtual reality. Bioengineering, 10(6), 721.


Magnuson, J. (2023). Neural and motor responses to mental and physical fatigue (Doctoral dissertation, University of British Columbia).