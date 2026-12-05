 # Mycotoxins in Beer | Food Safety & Data Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Research](https://img.shields.io/badge/Scientific_Research-Food_Safety-103E42)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This project presents a retrospective computational analysis of an original academic research study investigating the occurrence of mycotoxins in beer and their contribution to dietary exposure.

The project combines biochemistry, food safety, toxicology, statistical analysis, and Python-based data science to transform experimental and survey data into scientifically meaningful insights.

## Research Objectives

- Characterize beer consumption patterns across age groups.
- Analyze the occurrence and concentration of mycotoxins in beer.
- Evaluate differences in consumption using non-parametric statistical methods.
- Estimate dietary exposure to deoxynivalenol (DON).
- Develop deterministic exposure scenarios.
- Communicate scientific findings through data visualization.

## Dataset Overview

| Parameter | Value |
|---|---:|
| Survey respondents | 317 |
| Beer consumers | 248 |
| Age groups | 4 |
| Beer samples | 11 |
| Mycotoxins investigated | 8 |
| Dietary exposure scenarios | 24 |

The original research was conducted in Argentina and included industrial and craft beer samples.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-posthocs
- Google Colab
- Jupyter Notebook
- Microsoft Excel

## Analytical Workflow

1. Data de-identification and loading
2. Data cleaning and validation
3. Exploratory data analysis
4. Descriptive statistics
5. Non-parametric hypothesis testing
6. Effect size estimation
7. Post hoc multiple comparisons
8. Mycotoxin occurrence analysis
9. Dietary exposure assessment
10. Scientific interpretation and visualization

## Statistical Methods

- Descriptive statistics
- Consumption distribution analysis
- Percentile estimation
- Kruskal-Wallis H test
- Dunn's post hoc test
- Holm correction for multiple comparisons
- Effect size estimation
- Deterministic scenario analysis

## Key Findings

| Indicator | Result |
|---|---:|
| Beer consumers | 78.23% |
| Mean daily consumption among consumers | 252.27 mL/day |
| Median daily consumption | 200 mL/day |
| Kruskal-Wallis p-value | 0.01045 |
| Effect size | 0.0338 |
| DON detection frequency | 63.64% |
| Detected DON concentration range | 1.6–6.4 µg/L |
| Highest modeled EDI | 0.1792 µg/kg bw/day |
| Maximum modeled contribution to group TDI | 17.92% |

Statistically significant differences in estimated beer consumption were identified across age groups, although the overall effect size was small.

DON was detected in seven of the eleven analyzed beer samples.

None of the modeled exposure scenarios individually exceeded the reference group tolerable daily intake. However, the analysis does not account for total dietary exposure or modified forms of DON.
## Scientific Data Visualizations

### 1. Exploratory Data Analysis

![Consumption Distribution](figures/04_daily_consumption_distribution.webp)

Estimated daily beer consumption showed a positively skewed distribution, with a mean of 252.27 mL/day and a median of 200 mL/day.

### 2. Inferential Statistical Analysis

![Dunn Post Hoc Test](figures/06_dunn_posthoc_heatmap.png)

Dunn's post hoc test identified two statistically significant pairwise comparisons after Holm correction.

### 3. Mycotoxin Concentration Analysis

![DON Concentrations](figures/08_DON_concentrations.png)

DON was detected in 63.64% of the analyzed beer samples, with concentrations ranging from 1.6 to 6.4 µg/L.

### 4. Dietary Exposure Modeling

![Dietary Exposure Heatmap](figures/09_DON_exposure_heatmap.png)

A deterministic model evaluated 24 dietary exposure scenarios. The highest modeled exposure corresponded to 17.92% of the group TDI.

These estimates represent beer-related DON exposure only and should not be interpreted as evidence of overall dietary safety.

## Dietary Exposure Assessment

Estimated Daily Intake (EDI) was calculated using:

$$
EDI = \frac{C \times IR}{BW}
$$

Where:

- C: DON concentration (µg/L)
- IR: Daily beer consumption (L/day)
- BW: Body weight (kg)

The original exposure calculation was reproduced and extended through 24 deterministic scenarios combining different consumption levels and DON concentrations.

## My Contribution

### Original Academic Research

- Scientific literature review
- Consumer survey design
- Data collection and organization
- Data cleaning using Microsoft Excel
- Statistical analysis
- Beer sample selection and preparation
- Interpretation of analytical results
- Dietary exposure estimation
- Scientific abstract writing
- Poster development and conference presentation

### Retrospective Python Analysis

- Data preprocessing and validation
- Exploratory data analysis
- Statistical hypothesis testing
- Effect size estimation
- Scientific data visualization
- Analytical result verification
- Exposure scenario modeling
- Computational documentation

## Project Deliverables

- [Jupyter Notebook](Mycotoxins_Beer_Exposure_Analysis_Public.ipynb)
- Statistical analysis and scientific visualizations
- Dietary exposure assessment
- Professional scientific case study

## Study Limitations

- Limited number of analytical beer samples
- Self-reported consumption data
- Potential survey selection bias
- Fixed body weight assumption
- Unavailable analytical detection and quantification limits
- Exclusion of other dietary sources of DON
- Deterministic rather than probabilistic exposure modeling

The findings should not be interpreted as evidence of overall dietary safety.

## Data Availability & Reproducibility

Individual-level survey data are not publicly distributed to protect participant privacy.

The public notebook includes the analytical methodology, Python code, and selected aggregate results.

Full computational reproduction requires authorized access to the original dataset.

## Scientific Reference

EFSA CONTAM Panel (2017). Risks to human and animal health related to the presence of deoxynivalenol and its acetylated and modified forms in food and feed.

EFSA Journal, 15(9), 4718.

https://doi.org/10.2903/j.efsa.2017.4718

## About the Author

Biochemist with experience in clinical laboratories, academic research, scientific data analysis, and scientific writing.

Professional interests include food safety, toxicology, microbiology, mycology, bioinformatics, and applied data science.

---

*This project demonstrates the integration of life sciences and computational data analysis to address real-world scientific research questions.*
