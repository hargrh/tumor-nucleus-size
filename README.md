<picture><source media="(prefers-color-scheme: dark) and (max-width: 640px), (prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-dark.svg"><source media="(max-width: 640px), (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg"><img src="docs/banner-light.svg" alt="Nucleus size and breast cancer diagnosis. A biostatistics project at RPI, fall 2026." width="100%"></picture>

**Can the size of a cell's nucleus tell a cancerous breast tumor from a harmless one?**
I tested it in fall 2026 on a public dataset of 569 tumor samples, using one size measurement and two standard tests in R. Size alone was right for 92% of the samples it was fitted on, but it missed about 1 in 8 cancers.

**[The dataset (UCI, WDBC)](https://doi.org/10.24432/C5DW2B)** · [Back to my profile](https://github.com/hargrh)

## What I found

| Question | Result |
|---|---|
| Are the nuclei larger in malignant tumors? | Yes. Average perimeter of the largest nuclei was 141 in malignant samples and 87 in benign ones, about 60% larger ([plot](docs/size-by-diagnosis.png)) |
| Is that difference real? | Welch t-test: t = 25.33, p below 0.001. The gap is between about 50 and 59 units (95% confidence) |
| Does size predict the diagnosis? | Logistic regression: every 10 units of perimeter multiplies the odds of cancer by about 5.8 |
| How often is the model right? | 92% of the 569 samples. It caught 87% of cancers and cleared 95% of benign tumors |
| What does it miss? | 28 of 212 cancers were called benign, about 1 in 8 |

<img src="docs/logistic-curve.png" alt="S-shaped curve of predicted cancer probability against nucleus perimeter, crossing 50% at a perimeter of about 110. Benign samples cluster on the left, malignant on the right, with some overlap near the cutoff." width="520">

*Each dot is one tumor. The curve is the model's predicted chance of cancer, and it crosses 50% at a perimeter of about 110. The dots that sit on the wrong side of that line are the mistakes. Dots are nudged up and down slightly so they do not overlap.*

## How it works

1. **Start from public data.** The Wisconsin Diagnostic Breast Cancer (WDBC) set has 569 samples, 357 benign and 212 malignant. Cells were taken with a thin needle, photographed, and measured by software.
2. **Use one measurement.** The perimeter of the three largest nuclei in each image. It separates the two groups well and is easy to picture.
3. **Compare the groups.** A Welch t-test, because the two groups do not have equal spread. A Wilcoxon test agreed.
4. **Predict the diagnosis.** A logistic regression on size alone, with its assumptions checked, then a count of how many samples it labels correctly.

## Limits

- **Accuracy on new patients.** The 92% is measured on the same 569 samples used to fit the model. Testing it on new samples is the next step.
- **A diagnosis.** One size measurement misses about 1 in 8 cancers. It could support a pathologist, not replace one.
- **My own patients or lab work.** This is a public dataset, not samples I collected.
- **Real units.** The measurements come from images, so they are in image units, not micrometers.
- **Hand-written code.** An AI assistant wrote the R scripts and ranked the 30 measurements. I chose the dataset and the analysis plan, interpreted the results and presented them in class.

## What is in this repo

| File | What it is |
|---|---|
| `README.md` | This write-up |
| `docs/logistic-curve.png` | Predicted chance of cancer against nucleus perimeter |
| `docs/size-by-diagnosis.png` | Nucleus perimeter for benign and malignant samples |

The R script is not published here because this was graded coursework.

Harry Hargreaves. Final project for BIOL 4200 at Rensselaer Polytechnic Institute, October to December 2026.

Data: Wolberg, Street and Mangasarian, [Breast Cancer Wisconsin (Diagnostic)](https://doi.org/10.24432/C5DW2B), UCI Machine Learning Repository, licensed CC BY 4.0.
