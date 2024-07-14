## Papers's summaries

**Paper 1**: The paper starts by explaining how the brain anatomically changes throughout development. For example, the same thing I was taught in Brain and Behavior, such as that there is dendritic arborization, synaptogenesus, myelination, synaptic pruning etc. These changes in the neurons result in more brain volume. Because the brain physically changes, we would expect the function to also change with it. In terms of EEG, researchers have noticed that in children there is high theta power (4-7 Hz) in temporal and posterior regions (Benninger et al., 1984) and that this decreases with age. They also cite another study showing that 'alpha rhythmn increases in frequency from 8 Hz in childhood to 10 Hz in adolescence' (Smit et al., 2012). I am interpreting this as the highest peak in the alpha frequency band moves from 8 Hz to 10 Hz, thus if we were to analyzed this frequency band, it would be based on identifying the average frequency where this peak is the highest. When it comes to topography, the maturation of alpha rhythms beings in the posterior and ends in the anterior (Barriga-Paulino, 2012 and many more papers). They also state that beta maturation starts at central, goes to lateral and ends in frontal. The paper then switches to behaviors across development and how that change, researchers are then very interested in 'investigat(ing) these differences in behavioral development can be explained by **underlying changes in neural function**' (Durston & Casey, 2006). The paper uses this to cite several papers that have used MRI data to predict subject's age from anatomical brain structures using machine learning. These models in my opinion function well, with an error or .66 - 1.1 years. Doing this is expensive and a cheaper approach is to use EEG. Lastly, it is believed that an explanation from error in these models (also known as residual error) indicates 'a biomarker for brain maturation'(Franke et al., 2012).

The **goal** of this paper is to see how well the researchers can predict age from rs-EEG data (ages: 5, 7, 12, 14, 16, and 18). Another goal of this paper is to analyze longitudinal data. A third aim is genetics (will not be reported)


**Paper 2**: 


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



## References

Vandenbosch, M. M., van't Ent, D., Boomsma, D. I., Anokhin, A. P., & Smit, D. J. (2019). EEG‐based age‐prediction models as stable and heritable indicators of brain maturational level in children and adolescents. Human brain mapping, 40(6), 1919-1926.



## References from the papers

Benninger, C., Matthis, P., & Scheffner, D. (1984). EEG development of healthy boys and girls. Results of a longitudinal study. Electroencephalography and clinical neurophysiology, 57(1), 1-12.

Smit, D. J., Boersma, M., Schnack, H. G., Micheloyannis, S., Boomsma, D. I., Hulshoff Pol, H. E., ... & de Geus, E. J. (2012). The brain matures with stronger functional connectivity and decreased randomness of its network. PLoS one, 7(5), e36896.

Barriga-Paulino, C. I., Flores, A. B., & Gómez, C. M. (2011). Developmental changes in the eeg rhythms of children and young adults. Journal of Psychophysiology.

Durston, S., & Casey, B. J. (2006). What have we learned about cognitive development from neuroimaging?. Neuropsychologia, 44(11), 2149-2157.

Franke, K., Luders, E., May, A., Wilke, M., & Gaser, C. (2012). Brain maturation: predicting individual BrainAGE in children and adolescents using structural MRI. Neuroimage, 63(3), 1305-1312.