# Pulse & Pressure — D128 STEAM Showcase

An interactive cardiovascular education dashboard combining biology, physiology, programming, and multi-client data visualization.

## Features
- Create anonymous client profiles (age, height, and weight) and record repeated systolic, diastolic, and pulse measurements.
- Display a stylized semi-transparent anatomical illustration with a rib-cage structure, heart, and branching artery/vein network.
- Animate the heart and vessel flow using the active client's entered pulse rate.
- Show a beat-synchronized illustrative pulse waveform. This is generated animation, not an ECG or a physical sensor measurement.
- Compare the latest systolic, diastolic, and pulse values across anonymous client profiles.
- View separate systolic and diastolic history charts for all clients.
- Download each chart as a PNG image.
- Review the multi-client reading log and use fictional sample clients for demonstrations.
- All data remain in JavaScript memory in the open page. Refreshing clears the profiles and readings; nothing is uploaded to a server.

## Run locally
Open `index.html` in a modern browser with an internet connection. Chart.js is loaded from jsDelivr.

## Publish with GitHub Pages
Open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. Use the website URL shown in Pages settings after deployment completes.

## Privacy and health interpretation
- Use fictional client records for public demonstrations. Do not collect classmates' or visitors' personal health information. Real participant data should only be used in an approved setting with informed consent and appropriate adult/school oversight.
- Use anonymous client labels; do not enter names or identifying details.
- Age, height, and weight appear as profile context. The app does not calculate BMI, score body measurements, or compare clients' height/weight.
- The blood-pressure category guide uses the AHA framework for ages 13 and older. The app accepts profiles from age 13 upward. Younger children need pediatric interpretation based on age, sex, and height percentiles and are not categorized by this prototype.
- Low blood pressure is commonly described as below 90 systolic or below 60 diastolic mm Hg. The charts show these as educational reference boundaries, not diagnoses.
- A single reading does not diagnose hypertension. Clinical interpretation uses repeated, properly taken measurements and a person's overall context.
- The simulated pulse trace and moving vessel animation are not ECG signals, medical measurements, or diagnostic tools.

## References
- American Heart Association, [Understanding Blood Pressure Readings](https://www.heart.org/en/health-topics/high-blood-pressure/understanding-blood-pressure-readings)
- American Heart Association, [Low Blood Pressure](https://www.heart.org/en/health-topics/high-blood-pressure/the-facts-about-high-blood-pressure/low-blood-pressure-when-blood-pressure-is-too-low)
- American Academy of Pediatrics, [Clinical Practice Guideline for Screening and Management of High Blood Pressure in Children and Adolescents](https://publications.aap.org/pediatrics/article/140/3/e20171904/38358/Clinical-Practice-Guideline-for-Screening-and)
