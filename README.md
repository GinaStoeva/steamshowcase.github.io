# Pulse & Pressure — D128 STEAM Showcase

An interactive cardiovascular education project combining biology, physics, programming, and live data visualization.

## Features
- Record systolic pressure, diastolic pressure, and pulse rate.
- Explore a stylized, semi-transparent anatomical figure with a rib-cage outline, heart, major arteries, and veins.
- Animate blood-flow paths and the heartbeat; adjust the animation speed or pause it.
- Select the heart, aorta, vena cava, or vessels to read short explanations.
- Compare the latest client reading with low-BP reference boundaries (90/60 mm Hg) and the Stage 2 hypertension threshold (140/90 mm Hg) in one live grouped bar chart.
- Track the client's systolic and diastolic readings in a separate live trend chart.
- Review session history, load fictional sample readings, and export readings as CSV.
- No names or identifying details are requested. Readings remain in browser memory and clear when the page is refreshed.

## Run locally
Open `index.html` in a modern browser with an internet connection. Chart.js is loaded from jsDelivr.

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Use the website address shown in the Pages settings after deployment completes.

## Scientific and safety notes
- Low blood pressure is commonly described as below 90 systolic or below 60 diastolic mm Hg.
- The elevated and hypertension category framework shown follows the American Heart Association guidance for ages 13 and older. Children under 13 need pediatric interpretation based on age, sex, and height.
- The graph shows 90/60 as the low-BP reference boundary and 140/90 as the Stage 2 hypertension comparison threshold. These are comparison values, not goals or diagnoses.
- A single entry cannot diagnose hypertension or hypotension. Clinical interpretation uses repeated, properly taken readings and a person's overall context.
- Low blood pressure is not always harmful; symptoms and personal history matter.
- The pulse slider changes the animation only; no sensor is connected. The anatomical figure is an educational schematic, not a complete anatomical map.
- Do not enter names or other identifying information. The prototype stores readings only in page memory; refreshing clears them.

## References
- American Heart Association, [Understanding Blood Pressure Readings](https://www.heart.org/en/health-topics/high-blood-pressure/understanding-blood-pressure-readings)
- American Heart Association, [Low Blood Pressure](https://www.heart.org/en/health-topics/high-blood-pressure/the-facts-about-high-blood-pressure/low-blood-pressure-when-blood-pressure-is-too-low)
- American Academy of Pediatrics, [Clinical Practice Guideline for Screening and Management of High Blood Pressure in Children and Adolescents](https://publications.aap.org/pediatrics/article/140/3/e20171904/38358/Clinical-Practice-Guideline-for-Screening-and-Management-of-High-Blood-Pressure-in-Children-and-Adolescents)
