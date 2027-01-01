# Ampicillin-Resistance-Analysis
Analysis of Ampicillin Resistance Patterns in Escherichia coli Using Python

Project Overview:-
This project explores ampicillin resistance patterns in Escherichia coli using a dataset obtained from the EMBL-EBI Antimicrobial Resistance (AMR) Portal. A total of 211 records from 2023 were analysed using Python to examine resistance and susceptibility patterns, MIC measurements, and differences between CLSI and EUCAST classifications. Exploratory data analysis, data visualisation and statistical methods, including the chi-square test and Cramér’s V, were used to investigate patterns and associations in the dataset.

Dataset Information:-
* Source: EMBL-EBI Antimicrobial Resistance (AMR) Portal
* Organism: Escherichia coli
* Antibiotic: Ampicillin
* Collection year: 2023
* Total records: 211
* Unique BioSample IDs: 211
* Features: 30 columns

Project Objectives:-
* To examine the distribution of ampicillin-resistant and susceptible E. coli records.
* To explore the distribution of Minimum Inhibitory Concentration (MIC) measurements.
* To compare resistance classifications based on CLSI and EUCAST standards.
* To examine agreement between original and updated resistance classifications.
* To investigate the association between AST standards and resistance phenotypes using statistical analysis.
* To understand antibiotic resistance patterns through data visualisation.

Tools and Libraries
* Python – Programming language
* Google Colab – Development environment
* Pandas – Data manipulation and analysis
* NumPy – Numerical operations
* Matplotlib – Data visualisation
* Seaborn – Statistical visualisation
* SciPy – Statistical testing

Methodology

The analysis was carried out using Python in Google Colab through the following steps:

1. Data Collection: Obtained the 2023 Escherichia coli ampicillin dataset from the EMBL-EBI AMR Portal.
2. Data Inspection: Examined the dataset structure, column names, data types and missing values.
3. Data Cleaning: Checked for duplicate records and assessed missing values in relevant columns.
4. Exploratory Data Analysis: Analysed resistance and susceptibility counts, MIC measurements and AST standard distributions.
5. Classification Comparison: Compared original resistance phenotypes with updated CLSI and EUCAST classifications.
6. Data Visualisation: Created plots to present resistance patterns and MIC distributions.
7. Statistical Analysis: Applied statistical methods to investigate the association between AST standards and resistance phenotypes.

Statistical Analysis:-
The following statistical methods were used:
* Chi-square test of independence: Used to investigate the association between AST standards (CLSI and EUCAST) and recorded resistance phenotypes.
* Cramér’s V: Used to measure the strength of the association observed in the chi-square test.

Statistical Results:-
* Chi-square statistic: 22.85
* Degrees of freedom: 1
* P-value: 1.75 × 10⁻⁶
* Cramér’s V: 0.329

The results indicated a statistically significant association between AST standard and resistance phenotype, with a moderate association strength.

Results and Key Findings:-
1. Resistance Distribution
* Resistant records: 184 (87.20%)
* Susceptible records: 27 (12.80%)

2. AST Standard Distribution
* CLSI: 149 records
* EUCAST: 62 records

3. Resistance Percentage by AST Standard
AST Standard	Resistant	Susceptible
CLSI	         94.63%	   5.37%
EUCAST         69.35%  	 30.65%

4. Comparison of Resistance Classifications
The original resistance phenotype was compared with updated CLSI and EUCAST classifications:-
* Agreement with updated CLSI classification: 98.58% (208/211 records).
* Agreement with updated EUCAST classification: 100% (211/211 records).
Three records were classified as intermediate under the updated CLSI classification, while their original and updated EUCAST classifications were resistant.

5. Statistical Findings
The chi-square test indicated a statistically significant association between AST standard and resistance phenotype (p < 0.05). Cramér’s V (0.329) suggested a moderate association.

Visualisations:-
1. Ampicillin Resistance Distribution
2. MIC Measurement Distribution
3. Resistance Percentage by AST Standard
4. Agreement of Updated Classifications with Original Phenotype

Conclusion:-
This project explored ampicillin resistance patterns in Escherichia coli using Python and statistical analysis. A high proportion of the analysed records were classified as resistant to ampicillin. The analysis also identified differences in resistance percentages between CLSI and EUCAST groups, along with a statistically significant association between AST standard and recorded resistance phenotype. This project provided practical experience in handling biological datasets, performing exploratory data analysis, creating visualisations and applying statistical methods to interpret antimicrobial resistance data.

Limitations:-
* The analysis included only 211 records, which may not represent the wider population of E. coli isolates.
* Only one bacterial species and one antibiotic were studied.
* The dataset was restricted to the year 2023.
* Missing metadata limited some additional analyses.
* Differences in isolate composition and testing conditions may influence comparisons between CLSI and EUCAST groups.
* The observational findings cannot establish causation.

Dataset Source
The dataset was obtained from the EMBL-EBI Antimicrobial Resistance (AMR) Portal.
link:https://www.ebi.ac.uk/amr/
Organism: Escherichia coli
Antibiotic: Ampicillin
Year: 2023
Records analysed: 211
