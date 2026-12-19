---
title: Cymbal Analysis
description: An interactive engineering analysis tool exploring the acoustic characteristics of drumkit cymbals.
image: https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_freq_spectrum_log-log.png
---

# Cymbal Analysis

## Exploring the relationship between acoustic characteristics and the perceived sound of cymbals

What makes a cymbal sound bright or dark? What distinguishes a dry cymbal from one with a complex wash of sound?

This project is an interactive engineering analysis tool exploring ways to visualise and better understand the acoustic characteristics of drumkit cymbals.

---

## The Observation

Drummers use a wide range of subjective terms to describe the sound of cymbals, including bright, dark, dry and washy.

Cymbals vary considerably in diameter, weight, thickness, shape, material and manufacturing technique, and many have several holes in them. 
Even cymbals of similar dimensions can sound noticeably different. Similarly, two cymbals of similar appearance could be defined as being either a 'ride' cymbal or a 'crash' cymbal.

I was interested in whether the subjective language used by drummers could be associated with measurable acoustic properties.

---

## The Hypothesis

Different perceived characteristics of cymbal sounds may be associated with particular features of their audio signals.

For example:

- **Bright or dark** – The relative distribution of energy across higher and lower frequencies.
- **Sustain** – The rate at which sound energy decays after the cymbal is struck.

Could digital signal processing and data visualisation help us better understand these relationships?

---

## The Experiment

I developed an interactive tool that analyses recordings of cymbals of different diameters, weights and types.

Users can select a cymbal, listen to its recording and explore its acoustic characteristics through a series of visualisations and metrics.

The analysis is performed in both the time and frequency domains, examining not only which frequencies are present, but also how they change as the sound develops and decays.

The following sections illustrate the analysis of a **Sabian 20-inch, 2786g ride cymbal**, struck as a crash.

---

## Understanding Frequency Bands

To aid interpretation, the audible frequency range is divided into eight bands, ranging from sub-bass to the highest audible frequencies.

A consistent colour scheme is used throughout the tool to help users identify these frequency bands across different visualisations.

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_freq_bands_definition.png"
       alt="Definition and colour coding of the eight audio frequency bands"
       style="width: 60%; height: auto;">
  <figcaption><em>Frequency bands used throughout the analysis.</em></figcaption>
</figure>

---

## Frequency Spectrum

A Fast Fourier Transform (FFT) is used to examine the frequency components of the recorded sound.

Unlike instruments that produce a clearly defined musical note, cymbals generate complex combinations of frequencies that are not necessarily harmonically related.

Visualising the frequency spectrum allows us to investigate the distribution and relative prominence of these frequencies.

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_freq_spectrum_log-log.png"
       alt="Logarithmic frequency spectrum of the Sabian 20-inch ride cymbal"
       style="width: 100%; height: auto;">
  <figcaption><em>Frequency spectrum of the ride cymbal, displayed using logarithmic frequency and decibel amplitude scales.</em></figcaption>
</figure>

---

## Distribution of Sound Energy and Number of Peaks

The analysis calculates the proportion of sound energy within each frequency band and the number of peaks in the top 20.

This provides a quantitative way of exploring the balance between lower and higher frequencies, potentially helping to explain why some cymbals are perceived as brighter or darker than others.

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_freq_band_energy.png"
       alt="Distribution of sound energy across frequency bands"
       style="width: 100%; height: auto;">
  <figcaption><em>The distribution of sound energy and prominent frequency peaks across the frequency bands.</em></figcaption>
</figure>
<br>
For this particular cymbal, the three bands containing the most energy are:

| Frequency band | Frequency range | Proportion of total energy |
| --- | --- | --- |
| Midrange | 500–2,000 Hz | 39% |
| Low midrange | 250–500 Hz | 38% |
| Upper midrange | 2,000–4,000 Hz | 11% |

Together, these bands account for approximately 88% of the recorded sound energy.

---

## Significant Frequencies

Rather than considering individual frequency peaks in isolation, it is also useful to identify the frequencies that collectively contribute a substantial proportion of the total sound energy.

Frequency components are ranked by their energy contribution. The tool examines the highest frequency required within the selected components as progressively more of the total energy is accounted for, up to 50%.

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_significant_frequencies.png"
       alt="Significant frequencies contributing up to 50 percent of the total audio signal energy"
       style="width: 100%; height: auto;">
  <figcaption><em>Exploring which frequencies collectively contribute the greatest proportion of the sound energy.</em></figcaption>
</figure>  
<br>
This provides another way to investigate whether the sound energy is concentrated within a relatively narrow set of frequencies or distributed more widely.
In this case, the most energy dense frequencies are firstly in the **250-500Hz low midrange**, then the **500-2kHz midrange** frequencies contribute, with just two specific frequencies in the **upper midrange** providing energy within the top 50% of all energy distribution.

---

## Frequency Characteristics Over Time

The sound of a cymbal is not static. Its acoustic characteristics evolve continuously from the initial strike through to the final decay.

Different frequency components may decay at different rates, changing the perceived sound of the cymbal over time.

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_freq_over_time_normalised.png"
       alt="Changes in sound energy within individual frequency bands over time"
       style="width: 100%; height: auto;">
  <figcaption><em>The evolution of normalised sound energy within each frequency band following the initial strike.</em></figcaption>
</figure>
<br>
Examining these changes provides insight into the relationship between the initial impact, the subsequent cymbal's sustain. 
For example, here the **250-500Hz lower midrange** and **500-2kHz midrange** bands maintain their high energy significantly longer over the course of 10 seconds than the other bands.

---

## Identifying Dominant Peak Frequencies Over Time

The most prominent peak frequency is identified within a series of small, overlapping time windows throughout the recording.

This makes it possible to visualise how these frequencies change as the cymbal vibrates and its sound decays.

K-means clustering is then applied to identify groups of frequently occurring dominant frequencies.

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_dominant_freq_over_time.png"
       alt="Dominant frequencies identified throughout the cymbal recording"
       style="width: 100%; height: auto;">
  <figcaption><em>Changes in the dominant frequency over time.</em></figcaption>
</figure>
<br>
For this recording, the three frequency cluster centres are:

- **239 Hz bass**
- **451 Hz low midrange**
- **33 Hz sub base**

These provide a compact representation of recurring dominant frequency regions within the evolving sound.

---

## Identifying Fundamental Pitches

A fundamental frequency is the lowest frequency of a harmonically related series of frequencies, if such a series is present.

Although cymbals are generally considered instruments of indefinite pitch, it is interesting to investigate whether elements of their sound exhibit harmonic characteristics.

Pitch estimation is applied throughout the recording, followed by clustering of the detected fundamental frequency estimates.

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_fundamental_pitches.png"
       alt="Estimated fundamental pitches throughout the cymbal recording"
       style="width: 100%; height: auto;">
  <figcaption><em>Estimated fundamental pitches at different points in the recording.</em></figcaption>
</figure>
<br>
For this recording, the two cluster centres are:

- **106 Hz bass**
- **213 Hz bass**

Interestingly, these frequencies are approximately an octave apart, and half the dominant peak values discovered above.
However, given the complex and often inharmonic nature of cymbal sounds, pitch estimates should be interpreted with caution.

---

## Cymbal Comparison
Here 3 cymbals of different sizes are compared size by side, a small 12 inch splash cymbal, a 16 inch crash cymbal, and the 20 inch ride cymbal.


### Audio

<figure style="margin: 1em 0;">
  <audio controls preload="none" style="width: 80%;">
    <source src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/2024-09-28%2012in419g%20(Sa%20splash)%20-%20stick%20-%20crash.wav"
            type="audio/wav">
  </audio>
  <figcaption><em>Sabian 12-inch, 419g splash cymbal.</em></figcaption>
</figure>

<br>

<figure style="margin: 1em 0;">
  <audio controls preload="none" style="width: 80%;">
    <source src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/2024-09-28%2016in1143g%20(Sa%20crash)%20-%20stick%20-%20crash.wav"
            type="audio/wav">
  </audio>
  <figcaption><em>Sabian 16-inch, 1143g crash cymbal.</em></figcaption>
</figure>

<br>

<figure style="margin: 1em 0;">
  <audio controls preload="none" style="width: 80%;">
    <source src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/2024-08-28%2020in2786g%20(Sa%20ride)%20-%20stick%20-%20crash.wav"
            type="audio/wav">
  </audio>
  <figcaption><em>Sabian 20-inch, 2786g ride cymbal.</em></figcaption>
</figure>

### Time waveforms

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_comparison_waveform.png"
       alt="Comparison of time waveform for three different cymbals"
       style="width: 100%; height: auto;">
  <figcaption><em>Comparison of time waveform.</em></figcaption>
</figure>
  
<br>

### Frequency bands

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_comparison_freq_bands.png"
       alt="Comparison of frequency bands for three different cymbals"
       style="width: 100%; height: auto;">
  <figcaption><em>Comparison of energy in frequency bands.</em></figcaption>
</figure>

<br>

### Frequency spectrum

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_comparison_freq_spectrum.png"
       alt="Comparison of frequency spectrum"
       style="width: 100%; height: auto;">
  <figcaption><em>Comparison of frequency spectrum.</em></figcaption>
</figure>

<br>

### Cumulative energy

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_comparison_cumul_energy.png"
       alt="Comparison of cumulative energy"
       style="width: 100%; height: auto;">
  <figcaption><em>Comparison of cumulative energy.</em></figcaption>
</figure>

<br>

### Dominant peak frequencies

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_comparison_peak_freq.png"
       alt="Comparison of dominant frequencies"
       style="width: 100%; height: auto;">
  <figcaption><em>Comparison of dominant frequencies.</em></figcaption>
</figure>

<br>

### Fundamental pitches

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/cymbal_analysis/main/images/2026-12-19_comparison_fundamental_pitch.png"
       alt="Comparison of fundamental pitches"
       style="width: 100%; height: auto;">
  <figcaption><em>Comparison of fundamental pitches.</em></figcaption>
</figure>

<br>


## Try It Yourself

👉[**Launch the Cymbal Analysis tool**](https://cymbalanalysis-uzfyekmvrxnjshc9ggy8t3.streamlit.app/)

[View the project repository](https://github.com/pierswalker71/cymbal_analysis)

## Technical Approach

The application is developed in Python and deployed as an interactive Streamlit application.

The analysis combines a range of signal processing and data science techniques:

- Audio waveform analysis and silence removal.
- Sound decay measurement.
- Fast Fourier Transform (FFT).
- Frequency band energy analysis.
- Spectral centroid, bandwidth, flatness and entropy.
- Short-time frequency analysis.
- Fundamental pitch estimation.
- Unsupervised clustering using K-means.
- Interactive data visualisation using Plotly.

---

## Further Exploration

The tool provides a potential means to investigate questions such as:

- Which acoustic metrics best correspond to descriptions such as bright, dark, dry or washy?
- How do cymbal diameter and weight influence frequency distribution and decay time?
- Do different frequency bands decay at different rates?
- How does striking the bow, bell or edge of a cymbal influence its sound?
- Can cymbals be grouped into meaningful acoustic categories using unsupervised machine learning?
- How consistently do musicians describe cymbals with similar measurable characteristics?

A natural next step would be to combine controlled audio recordings with subjective assessments from drummers, investigating which combinations of acoustic metrics best explain their perceptions.

The current tool is exploratory. Recording conditions, microphone placement and striking technique may have influenced the results.

---

## Portfolio Reflection

This project combines my interests in engineering, data science and percussion.

It demonstrates how digital signal processing and data visualisation can be used to investigate physical phenomena and provide insight into subjective human experiences.

It also illustrates a broader data science challenge: identifying measurable features that meaningfully represent characteristics which humans recognise intuitively but find difficult to define quantitatively.


---

**Technologies:** Python, Streamlit, Librosa, NumPy, SciPy, Scikit-learn, Plotly

**Methods:** Digital signal processing, Fourier analysis, spectral analysis, pitch estimation, unsupervised clustering

**Areas of interest:** Acoustics, audio engineering, human perception, exploratory data analysis

---

**← [Back to selected projects](https://pierswalker71.github.io/projects)**
