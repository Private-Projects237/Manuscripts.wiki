## Explanation

### Step 1: Calculate PSD from clean EEG data
The following explanations are from **ChatGPT** and **deepseek**, so it may not be super accurate. However, their responses were both essentially the same which gives me confidence. We first start with the power spectrum density (PSD)- so you must have this output ready either from using your own welch method function or `pwelch` with the correct specified parameters [see here for more information](https://github.com/Private-Projects237/EEG/wiki/custom-welch-function-vs-pwelch-function). 

Here is an example of what this would look like plotted.

| PSD Plotted (for one EEG Channel)|
|----------------------------------|
| ![Screenshot 2025-03-10 at 5 45 10 PM](https://github.com/user-attachments/assets/8c14459c-6368-4f4c-864b-f98d62cbe3b8) |


### Step 2: Create frequency bands (FB) of interest

- **delta (1-4 Hz)**: index power from the PSD by frequencies within 1-4 Hz
- **theta (4-8 Hz)**: index power from the PSD by frequencies within 4-8 Hz
- **alpha (8-12 Hz)**: index power from the PSD by frequencies within 8-12 Hz
- **beta (13-30 Hz)**: index power from the PSD by frequencies within 13-30 Hz

### Step 3: Calculating Power within FB 

- **Calculating absolute power**: Sum the power values within each frequency band.
- **Calculating mean power**: Average the power values within each frequency band
- **Calculating relative power**: Divide the sum power for each FB by the total power of FB then multiply by 100




