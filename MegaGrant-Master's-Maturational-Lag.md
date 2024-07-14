# Papers's summaries

## Paper 1

The paper starts by explaining how the brain anatomically changes throughout development. For example, the same thing I was taught in Brain and Behavior, such as that there is dendritic arborization, synaptogenesus, myelination, synaptic pruning etc. These changes in the neurons result in more brain volume. Because the brain physically changes, we would expect the function to also change with it. In terms of EEG, researchers have noticed that in children there is high theta power (4-7 Hz) in temporal and posterior regions (Benninger et al., 1984) and that this decreases with age. They also cite another study showing that 'alpha rhythmn increases in frequency from 8 Hz in childhood to 10 Hz in adolescence' (Smit et al., 2012). I am interpreting this as the highest peak in the alpha frequency band moves from 8 Hz to 10 Hz, thus if we were to analyzed this frequency band, it would be based on identifying the average frequency where this peak is the highest. When it comes to topography, the maturation of alpha rhythms beings in the posterior and ends in the anterior (Barriga-Paulino, 2012 and many more papers). They also state that beta maturation starts at central, goes to lateral and ends in frontal. The paper then switches to behaviors across development and how that change, researchers are then very interested in 'investigat(ing) these differences in behavioral development can be explained by **underlying changes in neural function**' (Durston & Casey, 2006). The paper uses this to cite several papers that have used MRI data to predict subject's age from anatomical brain structures using machine learning. These models in my opinion function well, with an error or .66 - 1.1 years. Doing this is expensive and a cheaper approach is to use EEG. Lastly, it is believed that an explanation from error in these models (also known as residual error) indicates 'a biomarker for brain maturation'(Franke et al., 2012).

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

Starts by defining the frequency bands, states that there are 4 'fundamental' or 'classical' rhythms, which are delta, theta, alpha and beta. They also talk about gamma but briefly. They say there are two major stages of development, the first is from birth to the end of the first year and the second is from the first year up to adolescents. For the latter, there is a 'slight' decrease in synaptic densities (synaptic pruning) and continuous dendritic growth. They then switch to how these neural processes start and end in the brain- called maturation, which begins in the posterior and ends in the frontal region. They cite a paper that states grey matter decreases with age (Shaw et al., 2006) and white matter increases up until year 20 (Sowell et al., 2002). A paper was cited saying that 'decrease of lower EEG frequencies in adolescents might be caused by synaptic pruning, typical of this developmental period'(Whitford et al., 2007). This next part is **critical**, it is known that with *increasing age* that 'lower frequencies decrease and higher frequencies increase' (Somsen et al., 1997). To be more specific, with age there is a decrease in delta and theta power and an increase in alpha and beta, which characterized brain maturation (Matoušek and Peterson, 1973). Again this shift from a decrease in power from lower frequencies and an increase in power from higher frequencies (not gamma) signifies or represents brain maturation. 


This next section will be explaining each frequency band in more detail and what their power represents in adolescents and in adults. Starting with **delta**, this frequency band is not super important except that is highly present in the first two years of life and then tend not to be present in adults when awake or sleep (I think they mean visually in real time). Delta are see in adults when they are asleep [Click here to view sleep EEG](https://www.learningeeg.com/normal-asleep). Next is **theta**, this is more commonly seen in childhood and 'decreases progressively with age'. It represents (idk in children or adults but probably adults) drowsiness and sleepiness, and apparently it appears when doing a task that requires attention or working memory (Puligheddu et al., 2005 - I'm skeptical of this citation). Theta in children (7-10) is more present in the 'posterior areas'. It is then suggested by the same guy (Puligheddu) that this theta activity could be a precursor to the 'adult alpha rhythm and could be related to maturation'.





## References

Vandenbosch, M. M., van't Ent, D., Boomsma, D. I., Anokhin, A. P., & Smit, D. J. (2019). EEG‐based age‐prediction models as stable and heritable indicators of brain maturational level in children and adolescents. Human brain mapping, 40(6), 1919-1926.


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