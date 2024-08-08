
```
library(readxl)
library(tidyverse)

# Set working directory
setwd("/Users/leandroledesma/Documents/Masters Project/articles/rsEEG power differences between poor and good spellers")

# Load in the data
data <- read_excel("TABLE; Spectral EEG Differences Between Groups.xlsx", sheet = "Sheet2")

# Transforming data into long format
frequency.topography <- select(data, Topography:Beta)
frequency.topography.long <- pivot_longer(frequency.topography, -Topography, names_to = "Frequency_Band", values_to = "Direction")
frequency.topography.long2 <- filter(frequency.topography.long, Direction != "NR")

# Quantifying the directions for topography and each of the four frequency bands
frequency.topography.count <- frequency.topography.long2 %>%
  group_by(Topography, Frequency_Band) %>%
  count(Direction) %>%
  mutate(Multiplier = ifelse(Direction == "+",
                             1, ifelse(Direction == "-",
                                       -1,0)),
         Direction.Quantified = n * Multiplier,
         Null.Findings = ifelse(Direction == "/", 1 * n, 0),
         Topography.Freq = paste(Topography, Frequency_Band)) %>%
  ungroup()

# Keeping variables of interest
frequency.topography.comp <- select(frequency.topography.count, Topography.Freq, Direction.Quantified, Null.Findings)

# Summarizing the overall direction results (Not including null findings)
frequency.topography.comp %>%
  group_by(Topography.Freq) %>%
  summarize(Final.Direction = sum(Direction.Quantified),
            Final.Null = sum(Null.Findings)) %>%
  arrange(Final.Direction) %>%
  view()





```