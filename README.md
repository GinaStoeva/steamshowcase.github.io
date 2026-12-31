# Pulse & Pressure — D128 STEAM Showcase

An interactive cardiovascular learning lab combining biology, physiology, mathematics, programming, and data visualization.

## Research question
How do systolic pressure, diastolic pressure, pulse rate, and derived pulse pressure vary across a set of fictional sample profiles—and how does the time between simulated pulse waves change with BPM?

## Hypothesis
A faster entered pulse rate shortens the interval between modeled beats (60 divided by BPM). Systolic and diastolic pressure remain distinct measurements, so they are tracked separately and compared with educational reference boundaries.

## Features
- Create anonymous profiles with age, height, and weight shown as context only.
- Record repeated systolic, diastolic, and pulse values for multiple fictional profiles.
- Explore a layered anatomical illustration with heart, rib-cage outline, branching arteries, and veins.
- Animate the heart, vessel flow, and an illustrative pulse-wave trace synchronized to entered BPM.
- Compare each profile's latest systolic, diastolic, and pulse values; inspect separate multi-client history charts.
- Calculate pulse pressure (systolic minus diastolic) and descriptive means across latest profile values.
- View a reference-category distribution for the latest entries in the demonstration dataset.
- Download charts as PNG images and export session records as CSV.
- Use a five-step guided tour, research-method explanation, and measurement-quality checklist.

## Method and limitations
The project uses manual entries and fictional demo profiles. Its animated pulse-wave trace is a mathematical illustration synchronized to BPM; it is not an ECG, a photoplethysmogram, a sensor result, or a medical measurement. The anatomy model is schematic.
Blood-pressure categories are educational reference comparisons for ages 13 and older, not a diagnosis. The low reference is below 90 systolic or below 60 diastolic mm Hg. Stage 2 hypertension uses 140 systolic or 90 diastolic mm Hg and above. A single entry does not diagnose hypertension; professional interpretation considers repeated, properly taken readings and personal context.
Age, height, and weight appear only in each anonymous profile and are not used to calculate BMI or rank bodies. Younger children need pediatric interpretation based on age, sex, and height percentiles; this project does not categorize children under 13.

## Privacy and demonstration
Use fictional data for a public showcase. Do not collect visitors' or classmates' personal health information. Real data should only be used in an approved setting with informed consent and appropriate adult/school oversight. Data remain in page memory and are cleared when refreshed; nothing is uploaded to a server.

## Measurement-quality notes
The American Heart Association recommends using a validated upper-arm monitor with the correct cuff size, resting quietly for at least five minutes, sitting with back supported and feet flat, supporting the bare arm at heart level, avoiding talking during the measurement, and taking two readings one minute apart. Follow the monitor instructions and healthcare professional guidance.

## Run and publish
Open `index.html` in a modern browser with an internet connection. Chart.js is loaded from jsDelivr.
For GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.

## References
- American Heart Association, [Understanding Blood Pressure Readings](https://www.heart.org/en/health-topics/high-blood-pressure/understanding-blood-pressure-readings)
- American Heart Association, [Home Blood Pressure Monitoring](https://www.heart.org/en/health-topics/high-blood-pressure/understanding-blood-pressure-readings/monitoring-your-blood-pressure-at-home)
- American Heart Association, [Low Blood Pressure](https://www.heart.org/en/health-topics/high-blood-pressure/the-facts-about-high-blood-pressure/low-blood-pressure-when-blood-pressure-is-too-low)
- American Academy of Pediatrics, [Clinical Practice Guideline for Screening and Management of High Blood Pressure in Children and Adolescents](https://publications.aap.org/pediatrics/article/140/3/e20171904/38358/Clinical-Practice-Guideline-for-Screening-and)
