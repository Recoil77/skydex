---
parent: jupiter-forty-one-moon-candidates
id: moonsearch-five-jupiter-arcs
title: 37 additional image positions for five of the Jupiter candidates
kind: follow-up
author: Anton Sibilev (@Recoil77)
date: '2027-01-01'
summary: I added 37 measurements on nights outside the published data for EMv21, EMv25, EMv26, EMv36 and EMv46. For EMv26, the longer arc predicts four withheld Subaru positions from December 2024 to 0.232″ radial RMS.
evidence:
  - label: Additional nights
    value: 28 counted by object across 17 UTC dates
  - label: Five combined fits
    value: 62 Magvas positions plus 37 MoonSearch positions, no ITF
  - label: EMv26
    value: The image arc extends from 2009–2019 to 2003–2024
reproduce:
  command: null
  files:
    - path: findings/followups/jupiter-forty-one-moon-candidates/code/moonsearch-five-jupiter-arcs/EMv26-DW70005.psv
      label: "EMv26 · 11 additional MoonSearch positions (ADES 2022)"
    - path: findings/followups/jupiter-forty-one-moon-candidates/code/moonsearch-five-jupiter-arcs/EMv46-D170025.psv
      label: "EMv46 · 9 additional MoonSearch positions (ADES 2022)"
    - path: findings/followups/jupiter-forty-one-moon-candidates/code/moonsearch-five-jupiter-arcs/EMv25-DW70010.psv
      label: "EMv25 · 7 additional MoonSearch positions (ADES 2022)"
    - path: findings/followups/jupiter-forty-one-moon-candidates/code/moonsearch-five-jupiter-arcs/EMv21-D170019.psv
      label: "EMv21 · 5 additional MoonSearch positions (ADES 2022)"
    - path: findings/followups/jupiter-forty-one-moon-candidates/code/moonsearch-five-jupiter-arcs/EMv36-U110016.psv
      label: "EMv36 · 5 additional MoonSearch positions (ADES 2022)"
    - path: findings/followups/jupiter-forty-one-moon-candidates/code/moonsearch-five-jupiter-arcs/exposures.csv
      label: "Source exposures, detectors and times for the 37 additions"
    - path: findings/followups/jupiter-forty-one-moon-candidates/code/moonsearch-five-jupiter-arcs/residuals.csv
      label: "East, north and radial residuals for all 99 positions"
    - path: findings/followups/jupiter-forty-one-moon-candidates/code/moonsearch-five-jupiter-arcs/predictions.csv
      label: "Predictions from a Jupiter Fitter refit of the Magvas data alone"
    - path: findings/followups/jupiter-forty-one-moon-candidates/code/moonsearch-five-jupiter-arcs/states.json
      label: "Combined orbital states and formal covariances"
  data_inputs: "Use one combined ADES file per object from the linked records, or add the five separate PSV files to the corresponding Magvas measurements in the parent study, grouping by candidate. Do not combine both versions. The states use au, days and TDB. The CSV plot shows radial offsets from the combined fits."
viewer_data:
  plot:
    made_from: {"file": "findings/followups/jupiter-forty-one-moon-candidates/code/moonsearch-five-jupiter-arcs/residuals.csv", "x": "year_utc", "y": ["radial_mas"], "by": "origin"}
    mode: "scatter"
    x_label: "UTC year"
    y_label: "Radial residual (mas)"
    series:
      - label: "Magvas"
        style: points
        points:
          [[2001.94, 57.4], [2001.94, 186.1], [2001.94, 139], [2001.94, 233.1], [2002.03, 95.3], [2002.03, 74], [2003.15, 179.6], [2003.15, 42.9],
           [2003.15, 216.1], [2003.15, 98.7], [2003.15, 27.9], [2003.15, 22.2], [2003.16, 59], [2003.16, 142.4], [2003.23, 124.4], [2003.23, 214.6],
           [2009.47, 144.6], [2009.47, 148.9], [2009.47, 170.2], [2009.47, 95.1], [2009.64, 183.8], [2009.64, 149.3], [2009.71, 35.2], [2009.71, 54.3],
           [2010.52, 51.6], [2010.52, 99.6], [2011.59, 98], [2011.59, 24.9], [2017.22, 211.2], [2017.22, 115.6], [2017.22, 181.9], [2017.22, 61.2],
           [2017.22, 86.4], [2017.22, 120.5], [2017.23, 130.3], [2017.23, 200], [2017.23, 255.6], [2017.23, 70.8], [2017.23, 95.7], [2017.23, 138.2],
           [2017.23, 172.2], [2017.23, 69.1], [2017.23, 100.8], [2017.23, 60.6], [2017.23, 89.8], [2017.23, 33], [2018.28, 176.2], [2018.28, 380.1],
           [2018.36, 226.1], [2018.36, 111.3], [2018.36, 121.8], [2018.36, 76.7], [2018.36, 173.5], [2018.36, 101.2], [2019.51, 149.2], [2019.51, 189.9],
           [2019.67, 110.7], [2019.67, 34.7], [2022.66, 137.8], [2022.66, 252.1], [2022.67, 146.9], [2022.67, 104.5]]
      - label: "MoonSearch"
        style: points
        points:
          [[2003.15, 277.3], [2003.19, 103.8], [2003.19, 142.7], [2003.31, 51.3], [2003.32, 65.5], [2003.32, 190.8], [2003.33, 25.7], [2003.33, 159.8],
           [2003.33, 60.6], [2003.98, 146.3], [2003.98, 78.5], [2010.52, 75.1], [2010.53, 172.8], [2010.53, 179.4], [2011.59, 102.7], [2011.59, 64.7],
           [2016.27, 43.6], [2016.27, 160], [2017.15, 37.1], [2017.15, 38.5], [2017.15, 13.7], [2017.15, 59.2], [2017.15, 101.4], [2017.15, 75.3],
           [2017.15, 39.2], [2017.15, 121.7], [2017.15, 66.2], [2017.15, 138.8], [2017.23, 269.4], [2017.23, 154.9], [2017.23, 174.9], [2017.3, 56],
           [2017.3, 107.5], [2024.92, 90.7], [2024.92, 77.4], [2024.92, 45.3], [2024.92, 156.2]]
---

## Findings

Thank you, Eric, for publishing the measurements and image list. My own search for motion in DECam and CFHT images led me to five of the same candidates. I found your SkyDex entry while checking for overlaps before posting our results.

I kept all 62 of your image positions for these objects. Of my 76 image measurements, 37 shared at least one exposure with yours and two more fell on nights you had already measured. I added only the remaining 37, on nights also absent from the ITF observations you listed.

- [EMv26 / DW70005](https://sso.fullnode.pro/n-sats/dw70005/#magvas) — 11 positions on 8 additional nights. The combined fit uses 19 positions, with 0.135″ radial RMS.
- [EMv46 / D170025](https://sso.fullnode.pro/n-sats/d170025/#magvas) — 9 positions on 7 additional nights. The combined fit uses 23 positions, with 0.125″ radial RMS.
- [EMv25 / DW70010](https://sso.fullnode.pro/n-sats/dw70010/#magvas) — 7 positions on 5 additional nights. The combined fit uses 17 positions, with 0.106″ radial RMS.
- [EMv21 / D170019](https://sso.fullnode.pro/n-sats/d170019/#magvas) — 5 positions on 4 additional nights. The combined fit uses 17 positions, with 0.142″ radial RMS.
- [EMv36 / U110016](https://sso.fullnode.pro/n-sats/u110016/#magvas) — 5 positions on 4 additional nights. The combined fit uses 23 positions, with 0.163″ radial RMS.

**EMv26** benefits most from the longer arc. I refitted the eight published positions with Jupiter Fitter. The four Subaru measurements on 2–3 December 2024 lay 8.86–9.08″ from that extrapolation. Adding my seven earlier measurements while keeping both December nights out of the fit reduced the prediction error to 0.232″ radial RMS. With the February 2003 position withheld instead, its offset was 0.300″.

For **EMv46**, we measured two of the same Subaru exposures on 22 June 2009. Our positions agree within 0.08″ on both. This checks the reductions on shared pixels.

ITF observations helped select orbital branches and guide archive searches. These are retrospective tests. The combined fits use image positions only, with diagonal astrometric weights. The plotted distances are in-fit radial residuals, in milliarcseconds.

[All five comparisons, exposure logs and interactive fits](https://sso.fullnode.pro/n-sats/image-search/) · [Additional ADES only](https://sso.fullnode.pro/n-sats/image-search/MoonSearch-additional.zip) · [Combined ADES](https://sso.fullnode.pro/n-sats/image-search/MoonSearch-combined.zip)

[Original measurements](https://github.com/dexes-org/skydex/tree/7752da6ef7f5168a9cd42479af251cae617f7bca/findings/code/jupiter-forty-one-moon-candidates) by Eric Michael Magvas, © 2026 Mars Projects LLC, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I regrouped them by object for the combined fits. I would welcome independent measurements on other nights.
