# Pulse & Pressure — D128 STEAM Showcase

**A biomedical research investigation into hypertension awareness, treatment, cardiovascular mechanics, and population-health evidence.**

## Primary research question
What do population-level hypertension data reveal about gaps in awareness, treatment, and control, and how can arterial resistance and compliance help explain pressure-wave behavior?

## Research rationale
Hypertension is a major cardiovascular health challenge, but prevalence alone does not describe the full public-health problem. Awareness, treatment, and control are distinct stages between having elevated blood pressure and having it recognized and managed. This investigation preserves each source's population, year, definition, and denominator rather than treating different surveys as interchangeable.

## Hypotheses
1. A substantial gap exists between the proportion of adults living with hypertension and the proportion whose blood pressure is controlled.
2. In a simplified resistance-compliance model with fixed inflow, increasing peripheral resistance will raise normalized pressure.
3. Changing arterial compliance will alter the model's pressure response and decay time constant.

## Study design
This is a **secondary-data analysis and computational physiology investigation**. It does not recruit participants, collect personal health information, or perform clinical measurements.

### Investigation 1 — Epidemiological evidence synthesis
- **WHO:** 2024 global estimates for adults aged 30–79. WHO reports 33% prevalence in this age group; among people with hypertension, 44% were unaware, 44% were diagnosed and treated, and 23% had controlled blood pressure.
- **CDC/NCHS:** NHANES estimates for U.S. adults aged 18+ during August 2021–August 2023. Hypertension prevalence was 47.7%; among adults with hypertension, 59.2% were aware, 51.2% were taking medication, and 20.7% had controlled blood pressure.

The project presents these as separate evidence profiles. It does **not** rank countries or claim a direct global-versus-U.S. difference because the sources differ in age range, period, survey design, and operational definitions. WHO's 44% unaware estimate is among people with hypertension, not all adults. WHO's diagnosed-and-treated indicator is not identical to CDC's separate awareness and medication indicators.

### Investigation 2 — Simplified cardiovascular model
The interactive model is a simplified, lumped resistance-compliance demonstration. It represents repeating simulated inflow pulses and pressure-dependent outflow through a resistance-controlled pathway. Arterial compliance represents how easily the modelled arterial compartment expands as blood enters; peripheral resistance represents opposition to outflow. The interface lets visitors vary each parameter independently and observe the resulting normalized pressure waveform.

- **Independent variables:** resistance and compliance multipliers.
- **Dependent outputs:** normalized pressure waveform, peak normalized pressure, and model time constant.
- **Controlled assumptions:** idealized inflow waveform, fixed heart rate, simulation duration, time step, and model structure.
- **Expected behavior:** with inflow fixed, greater resistance raises model pressure; compliance changes the rate of pressure response and decay.
- **Limitations:** normalized arbitrary units; single-compartment approximation; fixed parameters; no autoregulation, branching-vessel network, baroreflex, nonlinear wall mechanics, or patient-specific physiology. This is an educational model, not a validated clinical simulator.

## Results and interpretation
WHO reports 23% control among people with hypertension globally in its 2024 estimates; CDC/NCHS reports 20.7% control among U.S. adults with hypertension in 2021–2023. These are **not a direct head-to-head comparison**; they are separate estimates from different populations and methods. The evidence supports the conclusion that hypertension control remains a major public-health challenge.

The interactive physiology model illustrates how resistance and compliance influence a pressure waveform under fixed assumptions. Its output is simulated, not observed human physiology.

## Methodological strengths
- Uses public-health institutions and a national health examination survey source.
- Preserves denominator and time period for each statistic.
- Separates observational population evidence from theoretical simulation.
- Makes model assumptions visible and exposes parameters to inspection.
- Avoids causal claims from descriptive statistics and clinical conclusions from a simplified model.

## Limitations and future work
- This is a focused evidence synthesis, not a full systematic review or independent reanalysis of raw NHANES/WHO microdata.
- Published estimates differ in age range, dates, survey methods, and definitions; apparent percentage differences cannot be attributed to geography alone.
- The simplified resistance-compliance model is deliberately simplified and does not reproduce the full cardiovascular system.
- A future extension could analyze a harmonized public dataset with consistent definitions and age-standardized estimates, if comparable data are available.
- The project is not a medical device, diagnostic tool, or source of treatment advice.

## Features
- WHO and CDC/NCHS hypertension evidence dashboard.
- Separate population prevalence and hypertension care-cascade indicators.
- Interactive resistance-compliance model with normalized pressure waveform.
- Layered circulatory anatomy and educational arterial/venous return explanations.
- Fictional multi-profile blood-pressure entries, repeated readings, and descriptive charts.
- CSV and PNG export for project-generated demonstration data.
- Guided tour, methodology notes, measurement-quality checklist, and limitations.

## Safety, privacy, and demonstration
Use fictional profiles for the showcase. Do not collect visitors' or classmates' personal health information. No participants were recruited. Data entered into profile tools remain in the browser session and are cleared on refresh; nothing is uploaded. The model is not clinically validated and must not be used for health decisions.

## References
- World Health Organization. [Hypertension fact sheet (25 September 2025; 2024 global estimates)](https://www.who.int/news-room/fact-sheets/detail/hypertension)
- Fryar, C. D., Kit, B. K., Carroll, M. D., & Afful, J. (2024). [Hypertension Prevalence, Awareness, Treatment, and Control Among Adults Age 18 and Older: United States, August 2021–August 2023. NCHS Data Brief No. 511](https://www.cdc.gov/nchs/products/databriefs/db511.htm)
- CDC. [High Blood Pressure Facts](https://www.cdc.gov/high-blood-pressure/data-research/facts-stats/index.html)

## STEAM alignment
- **Science:** epidemiological evidence synthesis, cardiovascular physiology, explicit hypotheses, interpretation, and model limitations.
- **Technology:** interactive data presentation, client-side analysis, charting, data presentation, and exports.
- **Engineering:** computational model design, parameter testing, interface architecture, validation boundaries, and iterative development.
- **Mathematics:** percentages, denominators, model parameters, time constants, and quantitative waveform outputs.

Present the project as a **biomedical research investigation supported by an interactive computational laboratory**, not as a medical diagnostic application.


## Understanding the cardiovascular model

**Peripheral resistance** is the opposition blood encounters as it flows through smaller arteries and arterioles. Constricted or narrower vessels generally create more resistance. A hose analogy can help: a narrower opening makes it harder for water to pass. In the model, higher resistance makes it harder for the same simulated inflow to leave the arterial compartment, so pressure builds higher.

**Arterial compliance** describes how easily artery walls stretch as blood enters. More compliant arteries expand more for a given pressure change; less compliant (stiffer) arteries expand less, so the same added volume can cause a larger pressure change. Compliance is not the same as resistance: resistance concerns flow, while compliance concerns stretch and storage.

The educational model uses the simplified relationship C × dP/dt = Q_in(t) − P/R. Here, C is compliance, P is model pressure, t is time, Q_in(t) is simulated incoming flow, and R is peripheral resistance. In plain language, the model's pressure changes according to the difference between blood entering the compartment and blood leaving it. Compliance determines how much pressure changes for that imbalance. The R × C time constant describes how quickly the model pressure decays between inflow pulses. All outputs use normalized arbitrary units and are not clinical measurements or predictions.
