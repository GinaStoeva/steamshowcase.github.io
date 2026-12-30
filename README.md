# Pulse & Pressure — D128 STEAM Showcase

An interactive GitHub Pages educational project that combines biology, physics, data visualization, and front-end programming.

## Features
- Manually record systolic pressure, diastolic pressure, and pulse rate.
- Display live systolic and diastolic line charts with reference guide lines.
- Compare a single reading with educational blood-pressure categories.
- Explore an animated schematic human circulatory system, with red arterial pathways and blue venous return.
- Change the pulse animation speed, pause/resume, load fictional sample data, and export session readings to CSV.
- No account or personal identifier is requested. Readings are held only in page memory and are cleared when refreshed.

## Run locally
Open `index.html` in a modern browser with an internet connection. Chart.js is loaded from jsDelivr.

## Publish with GitHub Pages
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. GitHub Pages will publish the site at `https://ginastoeva.github.io/steamshowcase/` once deployment completes.

## Scientific and safety notes
- The low-BP comparison uses the commonly cited reference of below 90 systolic or below 60 diastolic mm Hg.
- The normal/elevated/stage 1/stage 2 framework shown is for ages 13 and older. Children under 13 need pediatric interpretation based on age, sex, and height.
- The app categorizes a single entry for demonstration only. It does not diagnose hypertension or hypotension and is not a medical device. Clinical assessment uses repeated, properly taken readings and a person's overall context.
- The pulse slider changes the animation only; it is not a sensor. The SVG is a simplified schematic, not a complete anatomical map of every vessel.
- Do not enter names or other identifying information. This prototype keeps entries only in JavaScript memory on the current page; refreshing clears them.

## References
- American Heart Association, [Understanding Blood Pressure Readings](https://www.heart.org/en/health-topics/high-blood-pressure/understanding-blood-pressure-readings)
- American Heart Association, [Low Blood Pressure](https://www.heart.org/en/health-topics/high-blood-pressure/the-facts-about-high-blood-pressure/low-blood-pressure-when-blood-pressure-is-too-low)
- American Academy of Pediatrics, [Clinical Practice Guideline for Screening and Management of High Blood Pressure in Children and Adolescents](https://publications.aap.org/pediatrics/article/140/3/e20171904/38358/Clinical-Practice-Guideline-for-Screening-and)
