# Pulse & Pressure — D128 STEAM Showcase

An interactive cardiovascular learning lab combining biology, physiology, mathematics, programming, epidemiology, and data visualization.

## Research question
How do sampling frequency and added noise affect the fidelity of a synthetic pulse waveform, and under what tested conditions does a moving-average filter reduce or increase reconstruction error?

## Hypothesis
Increasing the sampling frequency will generally provide a denser representation of the underlying synthetic waveform. Added noise is expected to increase error. A moving-average filter may reduce noise-related error, but an excessively wide window may blur waveform features and increase error. The direction and size of these effects are evaluated experimentally rather than assumed.

## Computational experiment
The Signal Fidelity Benchmark is a controlled, reproducible computational experiment:
- **Independent variables:** sampling frequency (12, 30, and 60 Hz), added uniform-noise amplitude (5%, 15%, and 25%), and moving-average window (selected by the user).
- **Dependent variable:** root-mean-square error (RMSE) between the known synthetic reference and the raw or filtered samples, evaluated at identical sample times.
- **Controlled variables:** waveform equation, 2.5-second duration, sample-time convention, filtering algorithm, and trial count.
- **Design:** 3 sampling frequencies × 3 noise levels × 5 deterministic trials = 45 runs per selected filter window.
- **Analysis:** mean raw and filtered RMSE are calculated for each condition and across all 45 runs. Negative percentage error change means filtering reduced error; positive means it increased error.
- **Reproducibility:** a fixed pseudo-random seed sequence regenerates the same benchmark output for the same settings.
- **Scope:** this is a synthetic signal-processing study. It is not a clinical trial, does not use human participants or patient data, and does not validate a blood-pressure monitor or medical device.

The project also includes an interactive signal studio where sampling rate, noise, and smoothing can be varied in real time. The benchmark makes the research question testable and provides numerical outcomes rather than relying only on visual impressions.

## Features
- Create anonymous profiles with age, height, and weight shown as context only.
- Record repeated systolic, diastolic, and pulse values for multiple fictional profiles.
- Explore a layered anatomical illustration with heart, rib-cage outline, branching arteries, and veins.
- Animate the heart, vessel flow, and an illustrative pulse-wave trace synchronized to entered BPM.
- Compare each profile's latest systolic, diastolic, and pulse values; inspect separate multi-client history charts.
- Calculate pulse pressure (systolic minus diastolic) and descriptive means across latest profile values.
- View a reference-category distribution for the latest entries in the demonstration dataset.
- Explore WHO global and CDC U.S. hypertension prevalence and awareness statistics, with time periods and denominators labelled.
- Learn what healthy blood pressure helps protect: the heart and blood vessels, brain, and kidneys.
- Complete a six-question multiple-choice wellness reflection that combines selected habit answers with the active profile's latest entry, if recorded. It gives general educational next steps—not a diagnosis, risk score, or treatment plan.
- Download charts as PNG images and export session records as CSV.
- Use a five-step guided tour, research-method explanation, and measurement-quality checklist.

## Global and U.S. statistics shown
- WHO estimates that 1.4 billion adults aged 30–79 had hypertension in 2024 (33% of that age group); about 600 million (44% of people with hypertension worldwide) were unaware.
- CDC/NCHS reported 47.7% hypertension prevalence among U.S. adults aged 18+ during August 2021–August 2023. Among adults with hypertension, 59.2% were aware and 20.7% had controlled blood pressure. The app derives approximately 40.8% unaware as 100% minus 59.2%.
- These statistics use different age groups, survey methods, periods, and hypertension definitions. They are contextual snapshots, not a strict country ranking. The WHO 44% figure is not 44% of all adults.

## Method and limitations
The project uses manual entries and fictional demo profiles. Its animated pulse-wave trace is a mathematical illustration synchronized to BPM; it is not an ECG, a photoplethysmogram, a sensor result, or a medical measurement. The anatomy model is schematic.
Blood-pressure categories are educational reference comparisons for ages 13 and older, not a diagnosis. The low reference is below 90 systolic or below 60 diastolic mm Hg. Stage 2 hypertension uses 140 systolic or 90 diastolic mm Hg and above. A single entry does not diagnose hypertension; professional interpretation considers repeated, properly taken readings and personal context.
The wellness questionnaire is a general health-education reflection. It does not calculate disease risk, provide a diagnosis, or prescribe treatment. If a recorded entry is outside the normal reference range, the app encourages proper repeat measurement and discussion with a trusted adult or healthcare professional.
Age, height, and weight appear only in each anonymous profile and are not used to calculate BMI or rank bodies. Younger children need pediatric interpretation based on age, sex, and height percentiles; this project does not categorize children under 13.

## Privacy and demonstration
Use fictional data for a public showcase. Do not collect visitors' or classmates' personal health information. Real data should only be used in an approved setting with informed consent and appropriate adult/school oversight. Data remain in page memory and are cleared when refreshed; nothing is uploaded to a server.

## Measurement-quality notes
AHA guidance recommends using a validated upper-arm monitor with the correct cuff size, resting quietly for at least five minutes, sitting with back supported and feet flat, supporting the bare arm at heart level, avoiding talking during the measurement, and taking two readings one minute apart. Follow monitor instructions and healthcare professional guidance.

## Run and publish
Open `index.html` in a modern browser with an internet connection. Chart.js is loaded from jsDelivr.
For GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.

## References
- World Health Organization, [Hypertension fact sheet (25 September 2025; 2024 global estimates)](https://www.who.int/news-room/fact-sheets/detail/hypertension)
- U.S. Centers for Disease Control and Prevention, [Hypertension Prevalence, Awareness, Treatment, and Control Among Adults Age 18 and Older: United States, August 2021–August 2023](https://www.cdc.gov/nchs/products/databriefs/db511.htm)
- U.S. Centers for Disease Control and Prevention, [About High Blood Pressure (updated October 2026)](https://www.cdc.gov/high-blood-pressure/about/)
- U.S. Centers for Disease Control and Prevention, [About Sleep](https://www.cdc.gov/sleep/about/index.html)
- American Heart Association, [Understanding Blood Pressure Readings](https://www.heart.org/en/health-topics/high-blood-pressure/understanding-blood-pressure-readings)
- American Heart Association, [Low Blood Pressure](https://www.heart.org/en/health-topics/high-blood-pressure/the-facts-about-high-blood-pressure/low-blood-pressure-when-blood-pressure-is-too-low)
- American Academy of Pediatrics, [Clinical Practice Guideline for Screening and Management of High Blood Pressure in Children and Adolescents](https://publications.aap.org/pediatrics/article/140/3/e20171904/38358/Clinical-Practice-Guideline-for-Screening-and)


## STEAM category alignment
The project's strongest category fits are **Science, Technology, and Engineering**. These are supported by distinct evidence rather than category labels alone:

- **Science:** cardiovascular physiology, a stated research question and hypothesis, derived measurements, population-health statistics, interpretation, and explicit model limitations.
- **Technology:** an interactive JavaScript application, client-side data handling, chart-based analytics, signal-processing controls, and CSV/PNG exports.
- **Engineering:** system architecture, iterative interface development, input validation, responsive design, and design constraints around privacy and scientific accuracy.

For judging, demonstrate each discipline separately: explain one physiological concept and its evidence; perform one live interaction that transforms data; then explain one design constraint, test, or iteration that improved the system. The project is not a medical device and does not produce clinical measurements or diagnoses. Category fit does not guarantee placement; judging criteria and presentation quality determine results.
