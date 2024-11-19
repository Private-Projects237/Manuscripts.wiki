# Overview

This wiki page is to keep track of some of the methods used for Nback and P300 papers in the literature. We need to know information from the following bullet points. We are not interested in how the EEG data was preprocessed. 

1. Sample size (repeated measures)?
2. Description of the Nback
3. How many Nback conditions were present?
4. How many trials were present for the Nback conditions?
5. What was the proportion of target and non-target trials for the Nback?
6. How many trials were needed for the P300 analysis?
7. What electrode/s were chosen to analyze the P300?
8. What statistical tests were used to analyze the Nback data?
9. What statistical test were used to analyze the Nback P300?

Use the information from here to help justify how you went about preprocessing and analyzing the Nback data. 

## Template:

1. sample size:
2. Nback: 
3. Conditions:
4. Trial Num:
5. Proportion: 
6. Trials Needed for P300:
7. P300 electrode:
8. Nback analysis:
9. P300 analysis:



## Key words used

These were the keywords used in Google Scholar:

- P300
- Nback

## Information from papers

### Brouwer et al., 2002

1. n=35 (repeated measures, block conditions)
2. Nback: Black letters presented on a grey screen. They were presented for 500 ms followed by 2000 ms inter-stimulus interval. 
3. Conditions: Three conditions (0-back, 1-back, 2-back). 3-back not used because it's too hard. 
4. Trial Num: Each condition 4 sessions * 2 repetitions * 48 trials = 384 trials. All three conditions = 1152
5. Proportion: 1/3 target: 2/3 non-target
6. Not mentioned
7. Did not analyze P300's but showed graphs of the difference between target and non-target trials for Fz, FCz, and Pz. They all produced P300s. 
8. They took trials and categorized them as 'hit', 'miss', 'correct rejection', 'false alarm'. They then took all the correct trials and divided it by the total number of trials, which they called fraction correct... I think this is stupid but w/e, average performance of 2-back was 0.89. They used a repeated measures ANOVA to compare faction correct across the three Nback conditions. They did another analysis where they compared the proportion of correct trials by trial type using repeated measures ANOVA. Lastly, they used repeated measures ANOVA to compare reaction time across the three Nback conditions. 
9. Hard to say, this was more of a EEG ML paper. 

| P300 at Pz   | 
| ------------- | 
| <img width="501" alt="Screenshot 2024-11-02 at 12 45 58 AM" src="https://github.com/user-attachments/assets/e34b0b46-aa3f-42e6-aa5c-0c97865903a8">|

### Wild-Wall et al., 2011

1. n=90 males.
2. Nback: Alphabet letters
3. Conditions: 2-back condition only
4. 388 trials
5. 20% target and 80% non-target
6. Not mentioned
7. They took 12 electrodes and grouped them by topography (frontal, central, parietal) or (left, midline, right) and analyzed P300 amplitude differences. They found greater P300 amplitude for midline central-parietal electrodes. 
8. They created a mixture of reaction time and accuracy as a performance measure, known as inverse efficient (IE). The units are in ms, and is argued 'to account for a possible trade off between speed and accuracy'. These inverse efficiencies (IE) were analyzes with regular ANOVAs including the factors trial-type and group.  
9. Used an ANOVA to identify P300 differences across scalp regions. The main focus was P300 differences between young and middle aged adults. 

<img width="350" alt="Screenshot 2024-11-02 at 12 15 36 AM" src="https://github.com/user-attachments/assets/9ec3196f-4a5e-41b0-a237-ab9aa4d5d50e">

## Evans et al., 2011

1. n=20 (repeated measures)
2. 1-back and 2-back; both had auditory and visual versions.
3. Trial Num: 2-back condition had 250 trials with 60 matches (24%)
4. Conditions: (1-back, 2-bac)
5. Proportion: 24% target 76% non-target
6. Trials Needed: Does not say 
7. Just stated 'parietal region' but did not specify electrodes used. The graph indicates Pz. 
8. Took probability values, Greenhouse-Geisser correction, then put then in a repeated analysis of covariance, with the modality (visual, auditory) and load (1-back, 2-back) as within subject factors. They report their findings as probabilities (pr- i think). 
9. 'Using P3b amplitude at Pz as the dependent variable,' they used a repeated measures ANOVA to real two main effects. They also showed their results nicely in tables. 

| P3b amplitudes larger in Parietal  | P300 at Pz | Accuracy, RT, P3b Table|
| ------------- | ------------- |-----|
| <img width="444" alt="Screenshot 2024-11-02 at 12 39 47 AM" src="https://github.com/user-attachments/assets/544f728e-9c77-43aa-9b24-27d9af57a8b6">| <img width="401" alt="Screenshot 2024-11-02 at 12 40 33 AM" src="https://github.com/user-attachments/assets/605ae920-fcce-425e-90fc-2bacdab753e7">  | <img width="474" alt="Screenshot 2024-11-02 at 12 43 05 AM" src="https://github.com/user-attachments/assets/c40ffcea-e628-4aa4-a184-fc99751d9bea">|


Watter et al., 2001

1. sample size: n=13 but 4 from this were excluded from ERP analysis due to insufficient trial numbers. 
2. Nback: Same circular target (fixed) but presented on different locations on a screen. N-back was based on the the shape appearing in the same position it was shown two trials back.
3. Conditions: 0-back, 1-back, 2-back, 3-back in this order
4. Trial Num: Each condition had 75+ trials * 3 blocks = 225 trials
5. Proportion: 1/3 match; 2/3 non-match
6. Trials Needed for P300: minimum 40 artifact free trials required per condition.
7. P300 electrode: Compared P300 with Fz, Cz, and Pz, with Pz creating the largest amplitude. 
8. Nback analysis: two-way (N-back task (4) X matching condition (2)) ANOVA with Geisser-Greenhose correction for mean reaction time and accuracy. 
9. P300 analysis: P300 amplitude analyzed with a three-way (N-back (4) x Match Condition (2) x Electrode (3)) ANOVA, with Geisser Greenhouse correction. They don't report main effects, just say that P300 peak amplitude was largest in the parietal region and decreased from 0-back to 3-back. 


| Nback Performance (Accuracy and RT) | P300 at Cz and Pz | P300 Amplitude across Topography |
| ------------- | ------------- |-----|
| <img width="433" alt="Screenshot 2024-11-02 at 11 45 19 AM" src="https://github.com/user-attachments/assets/9cb50398-90bc-4cea-b23e-20377d3b11e6">| <img width="444" alt="Screenshot 2024-11-02 at 11 47 10 AM" src="https://github.com/user-attachments/assets/f0c4543a-d9b5-42ef-b5a5-2ccf8b4bc749"> | <img width="403" alt="Screenshot 2024-11-02 at 11 48 23 AM" src="https://github.com/user-attachments/assets/186552c7-0512-4afe-a74b-7f8ded9542cb">|

### Scharinger et a., 2017


1. sample size: n=20
2. Nback: Digits 1-9, except 7 were shown on eight outer positions of a 3x3 grid. Participants had to look at the center of the screen. They were instructed to press a key if the stimulus they saw matched one n-steps back.
3. Conditions: Four N-back levels (1-back, 2-back, 3-back, 4-back) and there were three task conditions (digit value, position, form). The 4-back later becomes excluded from further analysis. 
4. Trial Num: 12 different task conditions had 3 blocks each, with 34 trials in each block. So 3 x 34 = 102 trials. 
5. Proportion: 1/3 matches and 2/3 mismatches
6. Trials Needed for P300: At least 50 artifact-free data epochs. They site someone saying these are known recommendations for conducting P300 data analysis (Duncan et al.,2009).
7. P300 electrode: Pz
8. Nback analysis: For RT correct trials, they used a one-factorial repeated-measures ANOVA for the factor WM-load. I think they also used the same for accuracy. 
9. P300 analysis: They used a two-factorial repeated-measures ANOVA with factors task (N-back, Dspan, Ospan) and WM-load (low, medium, high). 

| Nback Accuracy and RT | P300 at Pz | 
| ------------- | ------------- |
| <img width="477" alt="Screenshot 2024-11-02 at 3 17 03 PM" src="https://github.com/user-attachments/assets/6788ca86-69db-4c25-8bcc-458a4e4db6c9">| <img width="542" alt="Screenshot 2024-11-02 at 3 18 27 PM" src="https://github.com/user-attachments/assets/482f64f8-7958-42da-8217-289d054b68be"> | 

### Baker et al., 2019

1. sample size: n=63
2. Nback: It was an n-back with non-verbal emotional stimuli, which included the facial expression of actors (neutral, happy, or angry) with letters embedded over there. There were two N-back conditions, and the targets were letters that matched 2 letters back. Each condition had blocks and each block had 45 trials where 15 trials had neutral faces, 15 had happy faces, and 15 had angry faces. 
3. Conditions: 1-back and 2-back. 
4. Trial Num: Each condition had 6 blocks with 45 trials = 270
5. Proportion: 1/3 target 2/3 non-target
6. Trials Needed for P300: Not mentioned
7. P300 electrode: An average of Cp1, Cpz, Cp2, P1, Pz and P2
8. Nback analysis: Analyzed using a 2-way ANOVA for group (idk the levels), WM load (1-back, 2-back), and trial type (target, non-target). 
9. P300 analysis: Were analyzed using a 3-way ANOVA for group, WM load, and trial type. 

| Nback Accuracy | Nback RT | P300 | 
| ------------- | ------------- | ------------- |
| <img width="518" alt="Screenshot 2024-11-02 at 4 20 05 PM" src="https://github.com/user-attachments/assets/96899699-f64a-4da7-8e5f-277c05b1c95b">| <img width="515" alt="Screenshot 2024-11-02 at 4 20 26 PM" src="https://github.com/user-attachments/assets/e69135ee-3ea8-49ad-8f30-6c2cec2c2f06">| <img width="581" alt="Screenshot 2024-11-02 at 4 21 14 PM" src="https://github.com/user-attachments/assets/b041d476-85a3-4ef9-97b2-235a6dbe324d">|


### Chen et al., 2008

1. sample size: n = 60
2. Nback: They did N-back tasks (0-back, 1-back, 2-back). The stimuli were twenty words that are frequently used. 
3. Conditions: The conditions seem straight forward, it is just related to the N-back target rule.
4. Trial Num: Experimental blocks contained 64 trials (20 target and 44 non-target)
5. Proportion: ~30% Target and ~70% Non-target
6. Trials Needed for P300: At least 25 clean correct trials
7. P300 electrode: Doesn't really say.. maybe all of them of the 32 electrodes?
8. Nback analysis: They used an ANOVA to analyze response time and error rate with the between subject Task (spatial, verbal) and the within subject factors Stimulus (match, nonmatch), and N-back (0,1,2).
9. P300 analysis: It looks like they compared the difference of the P300 between N-back conditions- idk what they did but it is called shift effects. 

### Ren et al., 2023

1. sample size: 25 healthy college students
2. Nback: It is a visual b-back digital task where the stimuli were numbers. 
3. Conditions: 1-back, 2-back, and 3-back. 
4. Trial Num: Each test included 200 trials with 40 target stimuli. 
5. Proportion: ~17% Target and ~83% Non-Target
6. Trials Needed for P300: At least 15 clean correct trials
7. P300 electrode: Fz, F3, F4, Pz, P3, P4, Cz, C3, C4
8. Nback analysis: Reaction Time and accuracy (ratio of incorrect responses/total target trials and other accuracy measures) were investigated through a repeated measures ANOVA for three load levels.
9. P300 analysis: A three-way repeated measures ANOVA was used to analyze ERP components (P2, N2, P3, NSW) by the three loads (1-back, 2-back, 3-back), trial types (target and non-target), and electrodes (Fz, F3, F4, Pz, P3, P4, Cz, C3, C4).

## References

- Brouwer, A. M., Hogervorst, M. A., Van Erp, J. B., Heffelaar, T., Zimmerman, P. H., & Oostenveld, R. (2012). Estimating workload using EEG spectral power and ERPs in the n-back task. Journal of neural engineering, 9(4), 045008.

- Chen, Y. N., Mitra, S., & Schlaghecken, F. (2008). Sub-processes of working memory in the N-back task: An investigation using ERPs. Clinical Neurophysiology, 119(7), 1546-1559.

- Ren, M., Xu, J., Li, Y., Wang, M., Georgiev, G., Shen, L., ... & Shan, C. (2023). Neural signatures for the n-back task with different loads: an event-related potential study. Biological Psychology, 177, 108485.


## References from papers

- Wild-Wall, N., Falkenstein, M., & Gajewski, P. D. (2011). Age-related differences in working memory performance in a 2-back task. Frontiers in Psychology, 2, 186.

- Evans, J. L., Selinger, C., & Pollak, S. D. (2011). P300 as a measure of processing capacity in auditory and visual domains in specific language impairment. Brain research, 1389, 93-102.

- Watter, S., Geffen, G. M., & Geffen, L. B. (2001). The n-back as a dual-task: P300 morphology under divided attention. Psychophysiology, 38(6), 998-1003. 

- Scharinger, C., Soutschek, A., Schubert, T., & Gerjets, P. (2017). Comparison of the working memory load in N-back and working memory span tasks by means of EEG frequency band power and P300 amplitude. Frontiers in human neuroscience, 11, 6.

- Barker, R. M., & Bialystok, E. (2019). Processing differences between monolingual and bilingual young adults on an emotion n-back task. Brain and cognition, 134, 29-43.


## P300 Quality Control References

- This paper will not be discussed here but will be available in the P300 Overview wiki page.

- Duncan, C. C., Barry, R. J., Connolly, J. F., Fischer, C., Michie, P. T., Näätänen, R., ... & Van Petten, C. (2009). Event-related potentials in clinical research: guidelines for eliciting, recording, and quantifying mismatch negativity, P300, and N400. Clinical neurophysiology, 120(11), 1883-1908.



