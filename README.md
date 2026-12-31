# Pulse & Pressure — D128 STEAM Showcase

An interactive cardiovascular education dashboard combining biology, physiology, programming, and multi-client data visualization.

## Features
- Create anonymous client profiles with age, height, and weight as contextual fields.
- Record repeat systolic, diastolic, and pulse measurements for multiple client profiles.
- Explore a stylized semi-transparent anatomical figure with a rib-cage structure, beating heart, and branching artery/vein network.
- Animate the heart and vessel flow using the active client's latest entered pulse rate.
- Display a beat-synchronized illustrative pulse waveform. This is generated animation, not an ECG or a physical sensor measurement.
- Compare latest systolic, diastolic, and pulse values across anonymous client profiles.
- View separate systolic and diastolic history charts for all clients.
- Download the pulse waveform and each chart as a PNG image.
- Review a multi-client blood-pressure reading log and load fictional sample clients for demonstrations.
- All data remain in JavaScript memory in the open page. Refreshing clears profiles and readings; nothing is uploaded to a server.

## Run locally
Open `index.html` in a modern browser with an internet connection. Chart.js is loaded from jsDelivr.

## Publish with GitHub Pages
Open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. Use the website URL shown in Pages settings after deployment completes.

## Privacy and health interpretation
- Use fictional client records for public demonstrations. Do not collect classmates' or visitors' personal health information. Real participant data should only be used in an approved setting with informed consent and appropriate adult/school oversight.
- Use anonymous client labels; do not enter names or identifying details.
- Age, height, and weight appear only in the selected client's profile. Height and weight are not listed in the multi-client history, graphed against one another, or used to calculate BMI or a body score.
- The blood-pressure category guide uses the American Heart Association framework for ages 13 and older. The app accepts profiles from age 13 upward. Younger children need pediatric interpretation based on age, sex, and height percentiles; this prototype does not categorize them.
- Low blood pressure is commonly described as below 90 systolic or below 60 diastolic mm Hg. The charts show these as educational reference boundaries, not diagnoses.
- A single entry does not diagnose hypertension. Clinical interpretation uses repeated, properly taken measurements and a person's overall context.
- The simulated pulse trace and moving vessel animation are not ECG signals, medical measurements, or diagnostic tools.

## References
- American Heart Association, [Understanding Blood Pressure Readings](https://www.heart.org/en/health-topics/high-blood-pressure/understanding-blood-pressure-readings)
- American Heart Association, [Low Blood Pressure](https://www.heart.org/en/health-topics/high-blood-pressure/the-facts-about-high-blood-pressure/low-blood-pressure-when-blood-pressure-is-too-low)
- American Academy of Pediatrics, [Clinical Practice Guideline for Screening and Management of High Blood Pressure in Children and Adolescents](https://publications.aap.org/pediatrics/article/140/3/e20171904/38358/Clinical-Practice-Guideline-for-Screening-and)
