# Papers's summaries

## Paper 1

The paper starts by explaining how the brain anatomically changes throughout development. For example, the same thing I was taught in Brain and Behavior, such as that there is dendritic arborization, synaptogenesus, myelination, synaptic pruning etc. These changes in the neurons result in more brain volume. Because the brain physically changes, we would expect the function to also change with it. In terms of EEG, researchers have noticed that in children there is high theta power (4-7 Hz) in temporal and posterior regions (Benninger et al., 1984) and that this decreases with age. They also cite another study showing that 'alpha rhythmn increases in frequency from 8 Hz in childhood to 10 Hz in adolescence' (Smit et al., 2012). I am interpreting this as the highest peak in the alpha frequency band moves from 8 Hz to 10 Hz, thus if we were to analyzed this frequency band, it would be based on identifying the average frequency where this peak is the highest. When it comes to topography, the maturation of alpha rhythms beings in the posterior and ends in the anterior (Barriga-Paulino, 2012 and many more papers). They also state that beta maturation starts at central, goes to lateral and ends in frontal. 

The paper then switches to behaviors across development and how that change, researchers are then very interested in 'investigat(ing) these differences in behavioral development can be explained by **underlying changes in neural function**' (Durston & Casey, 2006). The paper uses this to cite several papers that have used MRI data to predict subject's age from anatomical brain structures using machine learning. These models in my opinion function well, with an error or .66 - 1.1 years. Doing this is expensive and a cheaper approach is to use EEG. Lastly, it is believed that an explanation from error in these models (also known as residual error) indicates 'a biomarker for brain maturation'(Franke et al., 2012).

The **goal** of this paper is to see how well the researchers can predict age from rs-EEG data (ages: 5, 7, 12, 14, 16, and 18). Another goal of this paper is to analyze longitudinal data. A third aim is genetics (will not be reported)

**Results**:

1) Random forrest (regression) and relevance vector machine had a 94-95% accuracy in predicting age

**Discussion (Takeaways)**:

- using rsEEG and ML led to better predictions of Age than MRI studies
- RVM was the best ML technique to predict age from rsEEG data
- They argue that children's brain activity that deviates from their age group have 'patterns more like younger or older ages'. 
- 'This study is the first to show that this prediction error was systematic and moderately to highly stable over a period of 1.5 years'
- '... prediction error is **not** random noise, but moderately stable over a period of about 1.5 years, and to a large extent influenced by a genetic background of the subject.'
- 'In parallel with the epigenetic clock ..., EEG-estimated brain maturation might become a tool that address questions concerning developmental trajectory.'
- 'Some studies have shown a relation between brain maturational level and phenotype (ADHD, impulsivity, IQ)'


## Paper 2

Starts by defining the frequency bands, states that there are 4 'fundamental' or 'classical' rhythms, which are delta, theta, alpha and beta (Salek-Haddadi et al., 2003). They also talk about gamma but briefly. They say there are two major stages of development, the first is from birth to the end of the first year and the second is from the first year up to adolescents. For the latter, there is a 'slight' decrease in synaptic densities (synaptic pruning) and continuous dendritic growth (Giedd, 2004; Keshavan et al., 2002) but this supports the idea that 'cerebral maturation progresses from posterior to frontal regions'. They then switch to how these neural processes start and end in the brain- called maturation, which begins in the posterior and ends in the frontal region. They cite a paper that states grey matter decreases with age (Shaw et al., 2006) and white matter increases up until year 20 (Sowell et al., 2002). A paper was cited saying that 'decrease of lower EEG frequencies in adolescents might be caused by synaptic pruning, typical of this developmental period'(Whitford et al., 2007). This next part is **critical**, it is known that with *increasing age* that 'lower frequencies decrease and higher frequencies increase' (Somsen et al., 1997). To be more specific, with age there is a decrease in delta and theta power and an increase in alpha and beta, which characterized brain maturation (Matoušek and Peterson, 1973). Again this shift from a decrease in power from lower frequencies and an increase in power from higher frequencies (not gamma) signifies or represents brain maturation. 

This next section will be explaining each frequency band in more detail and what their power represents in adolescents and in adults. Starting with **delta**, this frequency band is not super important except that is highly present in the first two years of life and then tend not to be present in adults when awake or relaxed (I think they mean visually in real time). Delta are see in adults when they are asleep [Click here to view sleep EEG](https://www.learningeeg.com/normal-asleep). Next is **theta**, this is more commonly seen in childhood and 'decreases progressively with age'. It represents (idk in children or adults but probably adults) drowsiness and sleepiness, and apparently it appears when doing a task that requires attention or working memory (Puligheddu et al., 2005 - I'm skeptical of this citation). Theta in children (7-10) is more present in the 'posterior areas'. It is then suggested by the same guy (Puligheddu) that this theta activity could be a precursor to the 'adult alpha rhythm and could be related to maturation'. For the alpha rhythm, it says there is a mean frequency of 10 Hz, I think this means visually when recording EEG data, alpha tends to be seen in most pre-adolescents as 10 oscillations in a second- it is achieved at the age of 10 (Niedermeyer, 2011 - original citation does not exist). Additionally alpha is seen in the frontal, central and occipital areas. As children get older (starting at 6 to 17) alpha in the lower part of the frequency band decreases and alpha in the higher part of the frequency band increases in terms of absolute power (Yordanova and Kolev, 1997). This makes sense, it's like the alpha peak we see gets shifted in a slightly higher frequency within the alpha frequency band. As an adult, however, this alpha rhythm has a maximum amplitude in parietal and occipital electrodes- confusing isn't it? It is strongest when the adult is relaxed and even more so when their eyes are closed. It also decreases (as would be expected) when eyes are open or when engaging in a cognitive task (Srinivasan, 1999). Lastly, for **beta** it is mostly distributed in the central and frontal regions and matures from central, to lateral ending in frontal (Can't cite this it is in Spanish). To learn more about what could be generating these rhythms in adults, read (Go ́mez, Marco-Pallare ́s, & Grau, 2006). 

In terms of EEG rhythms and maturation, the main takeaway is that theta and alpha (delta to an extent) mature from posterior to anterior regions. For beta it is more about central to lateral ending in frontal. Other interesting thins about rsEEG also known as **spontaneous EEG rhythms** is that they are affected/modulated by developmental disorders and other stuff. The authors also mention that even though children and adolescents seem to be going through changes behaviorally during this period, their EEG spectra does not really change that much and that at the age of 13, adolescents and adults have similar EEG patterns (John et al., 2022- used a more up to date citation, could be wrong). However, this does not mean children stop maturing at 13 since their brain is still changing (white and grey matter) and their behavior like executive functioning performance. 

The **goal** of this paper is to compare the EEG rhythms of children to a group of young adults to see which 'cerebral thythms are associated with maturation'. They are going to do analyses to investigate 'maturation' in terms of frequency changes across topography. They also use principle component analysis too in their analysis (probably to reduce the number of predictors in their models, idk). The groups were 24 children (mean age 10.08) and 24 young adults (mean age 20.46). 3 minutes eyes open rsEEG.

Calculating relative power (Data Normalization): You can do it in MATLAB, it implies that the 'sum of the spectral power of the four bands is 100 for each individual subject and electrode. Alpha relative power, for example, is calculated by the following equation for each individual and electrode: RP(alpha) = 100 x AP(alpha)/(AP(delta) + AP(theta) + AP(alpha) + AB(beta))'. 

**Results**

Used a mixed-model ANOVA on logarithm PSD of absolute powers, using group (children vs adults) as the main predictor, and frequency bands (delta, theta, alpha, beta) and regions (anterior, central, posterior) as the **within-subjects factors**  

1) Figure 1 shows that children have higher absolute power compared to adults for all frequency bands (not topography). In that same figure, comparing relative power of children and adults show that children tend to have lower alpha and beta relative power than adults and slightly higher delta and theta (tbh it looks almost the same). 
2) Figure 2 shows absolute and relative power for the frequency bands between children and adults across three different regions (anterior, central, and posterior). When looking at relative power, it seems that this difference in power is much larger in the posterior region than anterior and central- most pronounced in alpha.

**Conclusion/Discussion (Takeaways)**:
- 'In the present report, an inverse delta-alpha relationship has been obtained in relative power'
- 'As previously described, cerebral maturation entail a shift from low frequency bands (delta and theta), characteristic of children, to high frequency bands (alpha and beta), characteristic of young adults. In addition, the absolute power results showed more spectral power in all bands in the children than in the adults.'
- 'Spontaneous EEG cerebral maturation progresses from posterior to anterior areas, at least for delta and theta bands'
- 'Both age groups present similar brain topographies for delta and theta bands, but topographies for alpha and beta rhythms are even more similar between age groups.'
- 'Finally, we suggest that the maturation of alpha and beta is related to the reduction of delta generators'

## Paper 3

This paper starts off weird with 'Ontogenic(s)'. It then mentions that we can explore cortical maturation using resting state EEG recordings. Specifically they look at the amplitude of oscillations at different frequencies and their **peak frequencies**. They mention information the is also mentioned in other papers such as children aging result in diminishing absolute power for slow (lower) oscillations. And I think the next sentence is sayin that higher frequencies increase in power. Then they mention what I have also been noticing that some authors report a 'general decrease in absolute EEG power in all frequency bands' (Matoušek and Peterson, 1973; Wackermann and Matoušek 1998; Clark et al., 2001; Boord et al., 2007; Whitford et al., 2007) 'and others observed increases in the absolute or relative alpha-2 power' (Gasser et al., 1988). The authors dont use citations for this but state that as the 'brain matures', theta and alpha 1 (7.5-9.5 Hz) decreases but alpha 2 (9.5-12.5 Hz) increases. The latter, aka that alpha is most present in the parieto-occipital areas. So the conclusion from this and not surprisingly is 'Thus the investigation of brain maturation observe similar changes in slow frequencies and sometimes contradictory changes in high frequencies'. 

The **goal** of this study is to 'reveal the trends of EEG spectral power and frequency maturation according to the EEG frequency pattern types in school age children.' Sample size was 15 children starting at age 8 doing 3 minutes eyes closed rsEEG and recordings were taken once a year every year until the age 16-17. They did a frequency analysis for Alpha, makes sense why they did eyes-closed. They also did a spectral power analysis, where they averaged absolute power in the following frequency bands: delta, theta, alpha-1, alpha-2, beta-1, and beta-2.







## References

1) Vandenbosch, M. M., van't Ent, D., Boomsma, D. I., Anokhin, A. P., & Smit, D. J. (2019). EEG‐based age‐prediction models as stable and heritable indicators of brain maturational level in children and adolescents. Human brain mapping, 40(6), 1919-1926.


2) Barriga-Paulino, C. I., Flores, A. B., & Gómez, C. M. (2011). Developmental changes in the eeg rhythms of children and young adults. Journal of Psychophysiology.


3) Soroko, S. I., Shemyakina, N. V., Nagornova, Z. V., & Bekshaev, S. S. (2014). Longitudinal study of EEG frequency maturation and power changes in children on the Russian North. International Journal of Developmental Neuroscience, 38, 127-137.


## References from the papers

Benninger, C., Matthis, P., & Scheffner, D. (1984). EEG development of healthy boys and girls. Results of a longitudinal study. Electroencephalography and clinical neurophysiology, 57(1), 1-12.

Smit, D. J., Boersma, M., Schnack, H. G., Micheloyannis, S., Boomsma, D. I., Hulshoff Pol, H. E., ... & de Geus, E. J. (2012). The brain matures with stronger functional connectivity and decreased randomness of its network. PLoS one, 7(5), e36896.

Barriga-Paulino, C. I., Flores, A. B., & Gómez, C. M. (2011). Developmental changes in the eeg rhythms of children and young adults. Journal of Psychophysiology.

Durston, S., & Casey, B. J. (2006). What have we learned about cognitive development from neuroimaging?. Neuropsychologia, 44(11), 2149-2157.

Franke, K., Luders, E., May, A., Wilke, M., & Gaser, C. (2012). Brain maturation: predicting individual BrainAGE in children and adolescents using structural MRI. Neuroimage, 63(3), 1305-1312.

Shaw, P., Greenstein, D., Lerch, J., Clasen, L., Lenroot, R., Gogtay, N. E. E. A., ... & Giedd, J. (2006). Intellectual ability and cortical development in children and adolescents. Nature, 440(7084), 676-679.

Sowell, E. R., Trauner, D. A., Gamst, A., & Jernigan, T. L. (2002). Development of cortical and subcortical brain structures in childhood and adolescence: a structural MRI study. Developmental Medicine & Child Neurology, 44(1), 4-16.

Whitford, T. J., Rennie, C. J., Grieve, S. M., Clark, C. R., Gordon, E., & Williams, L. M. (2007). Brain maturation in adolescence: concurrent changes in neuroanatomy and neurophysiology. Human brain mapping, 28(3), 228-237.

Somsen, R. J., van't Klooster, B. J., van der Molen, M. W., van Leeuwen, H. M., & Licht, R. (1997). Growth spurts in brain maturation during middle childhood as indexed by EEG power spectra. Biological psychology, 44(3), 187-209.

Matoušek, M., & Petersén, I. (1973). Frequency analysis of the EEG in normal children and adolescents. In Automation of clinical electroencephalography (pp. 75-102). Raven Press New York.

Puligheddu, M., de Munck, J. C., Stam, C. J., Verbunt, J., de Jongh, A., van Dijk, B. W., & Marrosu, F. (2005). Age distribution of MEG spontaneous theta activity in healthy subjects. Brain topography, 17, 165-175.

Niedermeyer, E. (2011). Niedermeyer's electroencephalography: basic principles, clinical applications, and related fields. Lippincott Williams & Wilkins.

Yordanova, J., & Kolev, V. (1997). Alpha response system in children: changes with age. International Journal of Psychophysiology, 26(1-3), 411-430.

Srinivasan, R. (1999). Spatial structure of the human alpha rhythm: global correlation in adults and local correlation in children. Clinical Neurophysiology, 110(8), 1351-1362.

Gómez, C. M., Marco-Pallarés, J., & Grau, C. (2006). Location of brain rhythms and their modulation by preparatory attention estimated by current density. Brain research, 1107(1), 151-160.

John, E. R., Thatcher, R. W., & Harmony, T. (2022). Functional Neuroscience: 3 Volume Set. Taylor & Francis.

Matoušek, M., & Petersén, I. (1973). Frequency analysis of the EEG in normal children and adolescents. In Automation of clinical electroencephalography (pp. 75-102). Raven Press New York.

Wackermann, J., & Matoušek, M. (1998). From theEEG age'to a rational scale of brain electric maturation. Electroencephalography and clinical Neurophysiology, 107(6), 415-421.

Clarke, A. R., Barry, R. J., McCarthy, R., & Selikowitz, M. (2001). Age and sex effects in the EEG: development of the normal child. Clinical neurophysiology, 112(5), 806-814.

Boord, P. R., Rennie, C. J., & Williams, L. M. (2007). Integrating" brain" and" body" measures: correlations between EEG and metabolic changes over the human lifespan. Journal of Integrative Neuroscience, 6(01), 205-218.

Gasser, T., Verleger, R., Bächer, P., & Sroka, L. (1988). Development of the EEG of school-age children and adolescents. I. Analysis of band power. Electroencephalography and clinical neurophysiology, 69(2), 91-99.

Salek-Haddadi, A., Friston, K. J., Lemieux, L., & Fish, D. R. (2003). Studying spontaneous EEG activity with fMRI. Brain research reviews, 43(1), 110-133.

Giedd, J. N. (2004). Structural magnetic resonance imaging of the adolescent brain. Annals of the new york academy of sciences, 1021(1), 77-85.

Keshavan, M. S., Diwadkar, V. A., DeBellis, M., Dick, E., Kotwal, R., Rosenberg, D. R., ... & Pettegrew, J. W. (2002). Development of the corpus callosum in childhood, adolescence and early adulthood. Life sciences, 70(16), 1909-1922.



