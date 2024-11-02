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

## Key words used

These were the keywords used in Google Scholar:

- P300
- Nback

## Information from papers

### Brouwer et al., 2002

1. n=35 (repeated measures, block conditions)
2. Nback: Black letters presented on a grey screen. They were presented for 500 ms followed by 2000 ms inter-stimulus interval. 
3. Conditions: Three conditions (0-back, 1-back, 2-back). 3-back not used because it's too hard. 
4. Trial Num: 3 conditions * 4 sessions * 2 repetitions * 48 trials = 1152 trials
5. Proportion: 1/3 target: 2/3 non-target
6. Not mentioned
7. Did not analyze P300's but showed graphs of the difference between target and non-target trials for Fz, FCz, and Pz. They all produced P300s. 
8. They took trials and categorized them as 'hit', 'miss', 'correct rejection', 'false alarm'. They then took all the correct trials and divided it by the total number of trials, which they called fraction correct... I think this is stupid but w/e, average performance of 2-back was 0.89. They used a repeated measures ANOVA to compare faction correct across the three Nback conditions. They did another analysis where they compared the proportion of correct trials by trial type using repeated measures ANOVA. Lastly, they used repeated measures ANOVA to compare reaction time across the three Nback conditions. 
9. Hard to say, this was more of a EEG ML paper. 

### Wild-Wall et al., 2011

1. 90 males.
2. Alphabet letters
3. 2-back condition only
4. 388 trials
5. 20% target and 80% non-target
6. Not mentioned
7. They took 12 electrodes and grouped them by topography (frontal, central, parietal) or (left, midline, right) and analyzed P300 amplitude differences. They found greater P300 amplitude for midline central-parietal electrodes. 
8. They created a mixture of reaction time and accuracy as a performance measure, known as inverse efficient (IE). The units are in ms, and is argued 'to account for a possible trade off between speed and accuracy'. These inverse efficiencies (IE) were analyzes with regular ANOVAs including the factors trial-type and group.  
9. Used an ANOVA to identify P300 differences across scalp regions. The main focus was P300 differences between young and middle aged adults. 

<img width="350" alt="Screenshot 2024-11-02 at 12 15 36 AM" src="https://github.com/user-attachments/assets/9ec3196f-4a5e-41b0-a237-ab9aa4d5d50e">




## References

- Brouwer, A. M., Hogervorst, M. A., Van Erp, J. B., Heffelaar, T., Zimmerman, P. H., & Oostenveld, R. (2012). Estimating workload using EEG spectral power and ERPs in the n-back task. Journal of neural engineering, 9(4), 045008.

- Wild-Wall, N., Falkenstein, M., & Gajewski, P. D. (2011). Age-related differences in working memory performance in a 2-back task. Frontiers in Psychology, 2, 186.

## References from papers



