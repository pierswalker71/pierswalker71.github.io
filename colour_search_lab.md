---
title: Colour Search Laboratory
description: An interactive tool to explore how colour discrimination and prior expectations influence our ability to see hidden characters.
image: https://raw.githubusercontent.com/pierswalker71/Colour_search_lab/main/images/2026-12-19_colour_search_front_page.png
---

# Colour Search Laboratory

## Exploring the relationship between colour vision, expectation and visual discrimination

Does knowing where to look make something easier to see? And is knowing something is there the same as knowing what it is?

This project is an interactive experiment exploring how colour discrimination and prior expectations influence our ability to detect, recognise and identify visual information.

<figure>
  <img src="https://raw.githubusercontent.com/pierswalker71/Colour_search_lab/main/images/2026-12-18_search_field.png"
       alt="A rectangular field of coloured dots containing hidden characters"
       width="520">
  <figcaption><em>Can you detect anything hidden in this image? Can you recognise whether it has 1 or 2 characters? Can you identify what they are?</em></figcaption>
</figure>

---

## The Observation

Whenever I have seen a conventional colour blindness test, I know  I am looking for a number in the middle of a circle of coloured dots.

On another occasion, I was asked what colour the indicator light on a sandwich toaster was. Until that point, I hadn't even realised there was a light. Once I knew it was there, however, it became slightly easier to spot.

These two observations made me consider the relationship between expectation, visual search and colour perception.

---

## The Hypothesis

Knowing that a target exists, what form it takes and approximately where it is located may influence our ability to see it.

What would happen if these assumptions were removed from a conventional colour blindness test?

I was also interested in whether different levels of colour sensitivity are required for three increasingly demanding tasks:

- **Detection** – Can you see that something is present?
- **Recognition** – Can you distinguish its general form, such as whether there are one or two characters?
- **Identification** – Can you determine exactly which characters are present?

These levels are referred to as DRI, for Detection, Recognition and Identification.

---

## The Experiment

I developed an interactive tool that generates a rectangular field of coloured dots containing randomly positioned letters or numbers. Some trials contain no target at all.

The user therefore has no prior knowledge of where the target is located, how many characters it contains, whether they are letters or numbers, or even if a target is present.

Users can progressively adjust colour separation to explore their own detection, recognition and identification thresholds.

<!-- Image: A composite of three examples of the same target at increasing levels of colour separation. Keep all other parameters identical. -->

<figure style="margin: 1em 0;">
  <img src="https://raw.githubusercontent.com/pierswalker71/Colour_search_lab/main/images/2026-12-18_multiple_levels.png"
       alt="Three examples of the same hidden target at increasing levels of colour separation"
       style="width: 100%; height: auto;">
  <figcaption><em>The same target at increasing levels of colour separation. At what point can you detect, recognise and identify it?</em></figcaption>
</figure>

Additional controls allow users to explore the effects of:

- background luminance noise: greater noise makes spotting the target harder
- brightness contrast: making the target brighter makes spotting the target easier
- target size and boundary definition (clean border vs more fuzzy edge)
- background dot size
- probability of a target being present
- different types of colour vision deficiency

The tool uses seeded randomisation and shareable setup codes, allowing individual trials and sequences of trials to be reproduced under the same settings.

---

## Try It Yourself

👉[**Launch the Colour Search Laboratory**](https://pierswalker71.github.io/Colour_search_lab/colour_search.html)

[View the project repository](https://github.com/pierswalker71/Colour_search_lab)

---

## Technical Approach

The application is implemented as a single, self-contained HTML file using JavaScript and HTML Canvas. All images are generated dynamically within the browser.

The colour palette calculations draw on the mathematical model of colour vision deficiency developed by [Machado, Oliveira and Fernandes (2009)](https://doi.org/10.1109/TVCG.2009.113).

The application runs entirely on the user's device, requires no installation and does not collect participant data.

---

## Further Exploration

The tool provides a potential means to investigate questions such as:

- How much does prior knowledge of a target's location improve detection?
- How large is the gap between detection and identification thresholds?
- How does uncertainty about whether a target is present affect performance?
- How does background noise influence colour discrimination?
- How do these relationships vary between individuals with different colour vision characteristics?

A natural next step would be to introduce structured participant trials, recording accuracy and response times under controlled conditions to explore these hypotheses quantitatively.

The current tool is for fun only. It should not be used for the diagnosis of colour vision deficiency.

---

## Portfolio Reflection

It is interesting to explore colour-blindness and perceptual testing, building a tool that could could be used to explore hypotheses experimentally.

It demonstrates identifying colour discrimination variables, designing repeatable experiments and developing interactive tools to explore human behaviour.

It also illustrates an important consideration in the design of human-centred systems: the information available to a person, and their expectations about that information, may influence their ability to perceive and interpret it.

---

**Technologies:** HTML, CSS, JavaScript, HTML Canvas

**Methods:** Procedural image generation, mathematical colour modelling, seeded randomisation, experimental design

**Areas of interest:** Human factors, visual perception, accessibility, detection theory

---

**← [Back to selected projects](https://pierswalker71.github.io/projects)**
