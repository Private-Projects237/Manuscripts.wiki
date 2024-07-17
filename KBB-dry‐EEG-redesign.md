# Overview

To come up with an appropriate sample size to look for dry-EEG spectral differences between epilepsy and non-epilepsy children.


# Preliminary Analysis (Total Screened Children)

We are thinking about having four groups that are mutually exclusive:
- Learning difficulties
- Language difficulties
- Controls
- Other DD

Additionally, we want to exclude any children we suspect of having epilepsy (for now).
- Exclude Epilepsy
- Learning and Language
- Exclude young children (< 13)

The goal is to create a script that will group children into one of the four groups to be used for analysis or one of the three groups that will lead to exclusion- this will help us calculate how many children will be screened to reach our goal sample size. 


### Part 1: General data loading


```
# Load in packages
library(tidyverse)
library(readxl)
library(psych)


# Set the working directory
setwd("~/KBB_new_2")

# Load the ID data
Comprehensive.Screener.data <- read_excel("Comprehensive Screener Scoring.xlsx")

# Set the working directory
setwd("~/KBB_new_2/1_screener/final_data")

# Load in the binded data
Binded.data <- read_excel("All Children.xlsx")
```

### Part 2: Binding datasets together and removing incorrect screeners

```
# Keep variables of interest
Binded.data2 <- Binded.data %>%
  select(Child_ID, KBB_CFM_DD_type) %>%
  mutate(KBB_CFM_DD_status = ifelse(is.na(KBB_CFM_DD_type),"No","Yes"))

# Merge the datasets together
Comprehensive.Screener.data <- Comprehensive.Screener.data %>%
  left_join(Binded.data2, by = "Child_ID")

# Remove incorrect screeners
Comprehensive.Screener.data <- Comprehensive.Screener.data %>%
  filter(!(Overall.Summary %in% c("Recruited With Incorrect Screener",
                                "Incorrect Screener")))
```

### Part 3: Remove children outside acceptable age range (must have incorrect ages)

```
# Keep children with correct ages
Comprehensive.Screener.data2 <- Comprehensive.Screener.data %>%
  filter(Child_age > 2.5 & Child_age < 19)
```

### Part 4: Creating the group variables


```
# Creating a group variable
Learning <- c("CF17|CF18")
Language <- c("CF15|CF16")

# Use case_when function to create the groups
Comprehensive.Screener.data2 <- Comprehensive.Screener.data2 %>%
  mutate(Groups = case_when(
  Epilepsy == "Yes" ~ "Epilepsy",
  Child_age < 13 ~ "Too Young", 
  grepl(Learning, KBB_CFM_DD_type)  & !grepl(Language, KBB_CFM_DD_type) ~ "Learning-no language",
  !grepl(Learning, KBB_CFM_DD_type) & grepl(Language, KBB_CFM_DD_type) ~ "Language-no Learning",
  grepl(Learning, KBB_CFM_DD_type)  & grepl(Language, KBB_CFM_DD_type) ~ "Learning & language",
  is.na(KBB_CFM_DD_type) ~ "Control",
  !grepl(Learning, KBB_CFM_DD_type) & !grepl(Language, KBB_CFM_DD_type) ~ "DD no Learning nor Language",
  TRUE ~ "Error"
  ))
```

### Part 5: Display the prevalence of each group

```
# Obtain the prevalence of each group
data.frame(table(Comprehensive.Screener.data2$Groups)) %>%
  arrange(desc(Freq))

data.frame(prop.table(table(Comprehensive.Screener.data2$Groups))) %>%
  transmute(Var1, Percent = round(Freq,3)*100) %>%
  arrange(desc(Percent))
```

Below is the frequency and percentage of each group from the 2433 screeners so far recorded.

![Screen Shot 2024-07-16 at 6 51 50 PM](https://github.com/user-attachments/assets/8eab8356-829e-452e-931f-00d5eb6662f0)

![Screen Shot 2024-07-16 at 6 51 58 PM](https://github.com/user-attachments/assets/7a31de5f-83f5-46ab-9f50-2fabb8dd1fea)

We have been collecting screener data since 08/21/2023. Thus, these numbers represent screenings from the past ~11 months. With this in mind, we can predict that every year we will have ~2,700 screeners. We will continue to screen for the next three years, therefore our total screening numbers will be roughly ~10,800.

Using this number we can multiply it by the prevalence proportion for each group to calculate the expected final sample size.


| Groups  | Proportion | Expected n |
| ------------- | ------------- | ---|
| Too Young  | .649  | 7009 |
| Control  | .251  | 2711 |
| Epilepsy  | .046  | 497 |
| Learning-no Language  | .031 | 335 |
| DD no Learning nor Language  | .012  | 127 |
| Language- no Learning | .006  | 65 |
| Learning & Language | .005  | 54 |


# Preliminary Analysis (Total Recruited Children)

The code below does exactly the same as above except it only applies to children in the study that have been recruited. The function of these numbers is to give us an estimate of how many children make it into the study from those that were screened. Children here are those that were not excluded (physical impairments in non-DD and deaf, blind, or immobile for DD) and had a matched sibling pair. 

Again, the goal is to obtain the prevalence of the groups from above.

### Condense code

```
# Load in packages
library(tidyverse)
library(readxl)
library(psych)


# Set the working directory
setwd("~/KBB_new_2")

# Load the ID data
Comprehensive.Screener.data <- read_excel("Comprehensive Screener Scoring.xlsx")

# Set the working directory
setwd("~/KBB_new_2/1_screener/final_data")

# Load in the binded data
Binded.data <- read_excel("All Children.xlsx")

# Keep variables of interest
Binded.data2 <- Binded.data %>%
  select(Child_ID, KBB_CFM_DD_type) %>%
  mutate(KBB_CFM_DD_status = ifelse(is.na(KBB_CFM_DD_type),"No","Yes"))


# Merge the datasets together
Comprehensive.Screener.data <- Comprehensive.Screener.data %>%
  left_join(Binded.data2, by = "Child_ID")


# Set working directory
setwd("C:/Users/lledesma.TIMES/Documents/KBB_new_2/matched_siblings")

# Load recruited children
Recruited <- read_excel("Final ID Tracker.xlsx", sheet = "Siblings")

# Data cleaning
Recruited2 <- Recruited %>%
  select(Child_ID)

# Left_join this to the other datasets
Recruited2 <- Recruited2 %>%
  left_join(Comprehensive.Screener.data, by = "Child_ID")


# Remove incorrect screeners
Recruited2 <- Recruited2 %>%
  filter(!(Overall.Summary %in% c("Recruited With Incorrect Screener",
                                  "Incorrect Screener")))

# Keep children with correct ages
Recruited3 <- Recruited2 %>%
  filter(Child_age > 2.5 & Child_age < 19)

# Creating a group variable
Learning <- c("CF17|CF18")
Language <- c("CF15|CF16")

# Use case_when function to create the groups
Recruited3 <- Recruited3 %>%
  mutate(Groups = case_when(
    Epilepsy == "Yes" ~ "Epilepsy",
    Child_age < 13 ~ "Too Young", 
    grepl(Learning, KBB_CFM_DD_type)  & !grepl(Language, KBB_CFM_DD_type) ~ "Learning-no language",
    !grepl(Learning, KBB_CFM_DD_type) & grepl(Language, KBB_CFM_DD_type) ~ "Language-no Learning",
    grepl(Learning, KBB_CFM_DD_type)  & grepl(Language, KBB_CFM_DD_type) ~ "Learning & language",
    is.na(KBB_CFM_DD_type) ~ "Control",
    !grepl(Learning, KBB_CFM_DD_type) & !grepl(Language, KBB_CFM_DD_type) ~ "DD no Learning nor Language",
    TRUE ~ "Error"
  ))


# Obtain the prevalence of each group
data.frame(table(Recruited3$Groups)) %>%
  arrange(desc(Freq))

data.frame(prop.table(table(Recruited3$Groups))) %>%
  transmute(Var1, Percent = round(Freq,3)*100) %>%
  arrange(desc(Percent))
```

Below is the frequency and percentage of each group from the ~670 screeners so far recorded. The number do not add quite up because some subjects were given IDs even though they were not supposed receive them. 


![Screen Shot 2024-07-16 at 8 01 18 PM](https://github.com/user-attachments/assets/3ffb3e29-4626-4cb2-9da9-8cf13195a430)

![Screen Shot 2024-07-16 at 8 01 27 PM](https://github.com/user-attachments/assets/5afb82ba-b3de-4409-9c62-e70048ff7ecb)


Data collection will continue for another ~3 years, therefore we can take these numbers and multiply them by 4 to obtain an estimate of the final sample size at this rate. At this rate we should have ~2,700 children recruited with data collected by the end of the study. This is 1,300 short of what the grant promised. 


| Groups  | Recruited | Expected n |
| ------------- | ------------- | ---|
| Too Young  | 407 | 1628 |
| Control  | 100  | 400 |
| Epilepsy  | 73  | 292 |
| Learning-no Language  | 53 | 212 |
| DD no Learning nor Language  | 20  | 80 |
| Language- no Learning | 12  | 48 |
| Learning & Language | 9  | 36 |





# Paper summaries

## Paper 1

The second paragraph describes EEG and how it is used to diagnose epilepsy, classify the seizures types, and other stuff. There are in fact **different types of epilepsy**. They reference a study from Kenya where in people that have active convulsion epilepsy (ACE), 41% of them had an abnormal EEG (Munyoki et al., 2010. This seems off I think it is actually 39%).  

The **goal** of this study was to perform EEG on africans with ACE to determine the prevalence and patterns of abnormal EEG (I think). They did this across 5 sites and then compared this across sites (South Africa, Tanzania, Uganda, Kenya, Ghana). The prevalence of epilepsy in these five sites (from a previous study) were 7-15 per 1000 and were associated with multiple parasites. A paper to classify seizures can be found in Thurman et al., 2011.


Methods: A 3 minute **hyperventilation** EEG. They literally make them hyperventilate because that can trigger an *absence seizure*... 

**Results**

1)  


## Paper 2





## References

Kariuki, S. M., White, S., Chengo, E., Wagner, R. G., Kakooza-Mwesige, A., Masanja, H., ... & Newton, C. R. (2016). Electroencephalographic features of convulsive epilepsy in Africa: A multicentre study of prevalence, pattern and associated factors. Clinical Neurophysiology, 127(2), 1099-1107.

## References from papers

Munyoki, G., Edwards, T., White, S., Kwasa, T., Chengo, E., Kokwaro, G., ... & Newton, C. R. (2010). Clinical and neurophysiologic features of active convulsive epilepsy in rural Kenya: a population‐based study. Epilepsia, 51(12), 2370-2376.

Thurman, D. J., Beghi, E., Begley, C. E., Berg, A. T., Buchhalter, J. R., Ding, D., ... & ILAE Commission on Epidemiology. (2011). Standards for epidemiologic studies and surveillance of epilepsy. Epilepsia, 52, 2-26.