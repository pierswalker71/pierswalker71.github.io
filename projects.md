# Selected Projects
A collection of projects exploring the practical application of data science, AI, analytical methods and technology to a range of problems and ideas.

The projects can vary in scope and approach, from addressing operational challenges and decision-making needs to exploring techniques, tools or ideas. A common thread is an interest in understanding problems, working with data and developing useful solutions, with consideration for how technical approaches translate into practical value.

---

## Chronos Forecasting Tool

<img src="https://raw.githubusercontent.com/pierswalker71/chronos/main/images/6_Validation_out-of-sample_forecast_chart.png"
     alt="Forecast chart showing historical data and ensemble predictions with confidence bounds"
     width="600">

An interactive forecasting tool that trains an ensemble of machine learning models on historical time series data and combines their predictions into a single forecast with confidence bounds.

The tool guides users through a structured workflow: uploading data, checking quality, setting a forecast horizon then running the ensemble with automated model tuning, cross-validated back-testing and interpretable results. Forecast uncertainty is communicated visually through confidence bands derived from the spread of individual model predictions.

It is designed to give analysts and planners a rigorous, evidence-based forecast without requiring any knowledge of machine learning.

**Domain:** Operations, planning, demand forecasting  
**Problem type:** Time series forecasting, ensemble modelling  
**Users:** Analysts, operational planners, service managers  
**Methods:** Ensemble machine learning, cross-validation, automated hyperparameter optimisation  

**Tags:** `Forecasting` `Time series` `Ensemble modelling` `Decision support` `Streamlit app`

### 👉[**Read project case study**](https://pierswalker71.github.io/chronos)

[View project repository](https://github.com/pierswalker71/chronos)

---

## School Allocation Tool
<img src="https://raw.githubusercontent.com/pierswalker71/datascience_experiments/main/schools/images/school_allocation_map.png"
     alt="Map preview of the school allocation tool"
     width="500">
     
An interactive app designed to help local authorities create fair, geographically coherent and defensible school allocation groups.

The tool combines school-level data with official location information and generates proposed groups that balance school counts, pupil numbers and geographic practicality. Users can adjust assumptions, review summary metrics and inspect the proposed allocation on an interactive map.

It is designed as a prototype decision-support aid to give officers a useful starting point for scenario planning, discussion and refinement.

**Domain:** Local government, education  
**Problem type:** Operational allocation, decision support      
**Users:** Local authority officers, service managers, education teams      
**Methods:** Rule-based sorting and distribution, geospatial review, scenario testing

**Tags:** `Decision support` `Local Authority` `Operational planning` `Marimo app`


### 👉[**Read project case study**](https://pierswalker71.github.io/school_allocation)  

[View project repository](https://github.com/pierswalker71/datascience_experiments/tree/main/schools)  

---

## Simulation Optimisation

<img src="https://raw.githubusercontent.com/pierswalker71/Simulation_Optimisation/main/images/simulator_optimisation_output_scatter.JPG"
  alt="Scatter plot of simulation optimisation results showing performance and cost"
  width="600">

A prototype decision-support workflow showing how simulation, machine learning and optimisation can be combined to identify low-cost ways of achieving a target operational outcome.

The project treats a simulator as a black box, generates data from a range of input combinations, trains a surrogate regression model to approximate the simulator’s behaviour, and then uses optimisation to search for input settings that meet a target output at minimum cost.

It demonstrates how an organisation could move beyond manually testing individual scenarios towards a more systematic approach for resource planning, cost reduction and operational decision-making.

**Domain:** Operations, resource planning, simulation modelling  
**Problem type:** Simulation optimisation, cost-aware decision support  
**Users:** Analysts, operational planners, service managers, decision-makers  
**Methods:** Simulation, surrogate modelling, regression, global optimisation, scenario testing  

**Tags:** `Decision support` `Simulation optimisation` `Surrogate modelling` `Operational planning` `Python`

### 👉[**Read project case study**](https://pierswalker71.github.io/simulator_optimisation)

[View project repository](https://github.com/pierswalker71/Simulation_Optimisation)

---
## Colour Search Laboratory
<img src="https://raw.githubusercontent.com/pierswalker71/Colour_search_lab/main/images/2026-12-18_search_field.png"
  alt="Colour blindness search field showing coloured dots"
  width="600">
  
An interactive tool exploring how colour discrimination and prior expectations influence our ability to see hidden characters in colour blindness tests.

The project started with asking whether knowing where to look, and expecting something to be present, makes it easier to see?

The tool generates a random scene of coloured dots containing hidden characters at unpredictable locations, or no characters at all. 
Users can adjust the degree of colour separation between the characters and the background, then separately the level of background noise, and the brightness contrast to explore three distinct levels of visual discrimination: Detection, Recognition and Identification.

The project demonstrates at how a hypothesis about human perception can be translated into an interactive, repeatable experiment. It is intended for explorative use only and not any clinical diagnosis.


**Domain**: Human factors, visual perception, accessibility  
**Problem type**: Experimental design, perceptual sensitivity  
**Users**: Individuals exploring colour vision, educators, researchers  
**Methods**: Procedural image generation, mathematical colour modelling, controlled randomisation, sensitivity analysis  

**Tags**: `Human factors` `Experimental design` `Colour vision` `Interactive visualisation` `HTML/JavaScript`

### 👉[**Read project case study**](https://pierswalker71.github.io/colour_search_lab)

[View project repository](https://github.com/pierswalker71/Colour_search_lab)

---

## Cymbal Analysis

<img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_freq_spectrum_log-log.png"
     alt="Frequency spectrum of a cymbal crash"
     width="800">
     
An interactive engineering analysis tool exploring ways to visualise and better understand the acoustic characteristics of drumkit cymbals.

The project started with asking whether the subjective language used by drummers to describe cymbals, such as bright, dark, dry and washy, could be made made to match with measurable acoustic properties.

The tool uses recordings of cymbals of different sizes, weights and types to explore sound decay, frequency spectra, energy distribution and how frequency characteristics evolve over time. Users can listen to each cymbal and investigate its acoustic properties through interactive visualisations and descriptive statistics.

The project demonstrates how digital signal processing and data visualisation can be used to investigate physical phenomena and provide insight into subjective human experiences.

**Domain**: Acoustics, audio engineering, music  
**Problem type**: Exploratory analysis, acoustic characterisation  
**Users**: Musicians, audio engineers, acoustics enthusiasts  
**Methods**: Digital signal processing, Fourier analysis, spectral analysis, pitch estimation, K-means clustering  

**Tags**: `Signal processing` `Acoustics` `Exploratory data analysis` `Interactive visualisation` `Python` `Streamlit`

### 👉[**Read project case study**](https://pierswalker71.github.io/cymbal_analysis)

[View project repository](https://github.com/pierswalker71/cymbal_analysis)

---
**←[Back to home page](https://pierswalker71.github.io)**

