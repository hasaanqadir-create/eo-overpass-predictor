# 🛰️ eo-overpass-predictor - Know Exactly When Satellites Fly Over

[![Download eo-overpass-predictor](https://img.shields.io/badge/Download%20Now-Overpass%20Predictor-brightgreen?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hasaanqadir-create/eo-overpass-predictor)

eo-overpass-predictor is a friendly tool that tells you when Earth-observation satellites will pass over the piece of land you care about. No guesswork, no spreadsheets full of numbers you do not understand — just clear answers about when a satellite will be overhead and how much of your area it will actually capture.

You describe your area of interest — a field, a forest, a coastline, a whole province — and the tool works out exactly when Landsat 8, Landsat 9, or Sentinel-2 will sweep across it. You get a report you can open in Excel, and you get a live tracker view that looks and feels like a satellite-tracking website.

Whether you are planning a field campaign, waiting for a cloud-free image, or scheduling drone flights around satellite passes, this tool gives you the timing information you need before you head out.

---

## 🌍 What This Tool Actually Does

Satellites do not photograph the same place every day. They fly in paths, and each path covers a strip of ground called a swath. Sometimes a pass covers your whole area. Sometimes it only clips a corner. Knowing the difference matters a lot.

This application calculates that for you:

**Finds upcoming passes.** You choose your dates and your location, and the tool lists every satellite pass in that window — date, time, and how high the satellite will be in the sky.

**Tells you how much of your area gets covered.** Instead of just saying "a pass is happening," it reports a percentage: what portion of your chosen area of interest falls inside the satellite's imaging strip on that pass. A 100% pass is a full capture. A 12% pass barely grazes you.

**Cross-checks official acquisition plans.** The tool compares its own predictions against published acquisition plans from ESA, the European Space Agency. When the two agree, you can be confident. When they differ, you know to look closer.

**Gives you times you can trust.** Reports are written with proper time-zone handling — including daylight saving changes — so a 09:15 UTC pass is shown as the correct local clock time for your location, in summer and winter alike. Both UTC and local time appear side by side in the CSV output.

**Includes a live tracker.** A visual, n2yo-style tracker shows where the satellites are right now and where they are heading, so you can watch a pass approach in real time.

**Uses real orbital data.** Satellite positions are computed from fresh orbit information published by CelesTrak, using the standard SGP4 orbit model — the same mathematics professional tracking services rely on.

---

## 💻 Getting Started on Windows

Getting the application is straightforward. Visit this link to download the application:

### 👉 [https://github.com/hasaanqadir-create/eo-overpass-predictor](https://github.com/hasaanqadir-create/eo-overpass-predictor)

That page is the official home of the project and is where the latest version is always published.

Once you have the files on your computer:

1. Create a folder somewhere easy to find, such as `Documents\eo-overpass-predictor`. Avoid putting it on the Desktop, because some tools struggle with paths containing spaces.
2. Extract the contents of the download into that folder if the files arrive in a compressed package.
3. Open the folder and look for the notebook file, which ends in `.ipynb`. This is the main workspace where the workflow runs.
4. Right-click the notebook file and choose to open it with Jupyter Notebook if Jupyter is offered in the menu. If it is not offered, open Jupyter Notebook first from your Start menu, then browse to the folder and click the notebook file inside Jupyter.
5. The notebook will load in your web browser. This is normal — the notebook runs inside the browser, but everything happens on your own computer.

---

## 🧭 First-Time Walkthrough

The notebook is arranged as a sequence of steps, one beneath the other. You read a short explanation, then run the step, then see the result underneath it.

**Step 1 — Install what is needed.** The very first cell installs the small set of supporting parts the tool relies on. Run it once. It takes a minute or two and only needs doing one time.

**Step 2 — Fetch satellite orbits.** The next cell downloads current orbit data from CelesTrak. This keeps your predictions accurate, so run it whenever you start a new planning session.

**Step 3 — Describe your area.** You provide your area of interest as a shape file, a list of corner coordinates, or simply a bounding box — the smallest rectangle that covers your site. The notebook explains the accepted formats right above the cell.

**Step 4 — Choose your satellites and dates.** Pick Landsat 8, Landsat 9, Sentinel-2, or all three, then set a start date and an end date for your planning window.

**Step 5 — Run the prediction.** Run the cell and wait. A progress indicator shows the calculation working through each pass.

**Step 6 — Read your report.** A table appears directly below the cell, showing every pass, its timing, and its coverage percentage.

**Step 7 — Save your CSV.** The final cell writes a spreadsheet-friendly CSV file into the folder. Double-click that file and it opens in Excel with all your columns neatly separated.

**Step 8 — Open the live tracker.** The tracker section renders an interactive view of the satellites overhead right now, with their ground tracks drawn out ahead of them.

Run the cells in order the first time. After that, you only need to re-run the orbit download and the prediction steps whenever your dates or your area change.

---

## 📊 Understanding Your Results

Your CSV report contains one row per satellite pass. Here is what each column means in everyday terms:

**Satellite.** Which satellite makes the pass — Landsat 8, Landsat 9, or Sentinel-2.

**Date (local) and Time (local).** When the pass happens on your own clock, already adjusted for daylight saving.

**Date (UTC) and Time (UTC).** The same moment in universal time, useful when coordinating with colleagues in other countries.

**Max elevation (degrees).** How high the satellite climbs above your horizon. Higher numbers mean a better, more direct view. Very low numbers mean the satellite is barely skimming your horizon and the pass is often not worth using.

**Coverage (%).** The most important column. It tells you what share of your chosen area falls inside the imaging strip during that pass. 100% means your entire area is captured.

**Duration (seconds).** How long the satellite is above your horizon during that pass.

When sorting your report, sort by coverage first and elevation second. Those two columns together identify the passes genuinely worth planning around.

---

## 🧰 What You Need

The tool is designed for a standard Windows desktop or laptop. A reliable internet connection is required for downloading orbit data and for the live tracker, since both depend on fresh information from outside sources. Everything else — the calculations, the reports — happens locally on your machine.

Disk space needs are modest. Orbit data files are small, and CSV reports are measured in kilobytes. A screen resolution of 1280 by 720 or larger will keep the notebook and tracker comfortable to read.

Because the tool combines satellite orbits with geographic shapes and time-zone rules, a handful of supporting parts are used. If one is not already present on your computer, the first notebook cell installs it automatically. No manual setup is asked of you.

---

## ❓ Troubleshooting

**The notebook opens but cells will not run.** Make sure Jupyter is started from the folder that contains the notebook, not from somewhere else. Close the browser tab, reopen Jupyter from that folder, and try again.

**Orbit download fails.** Check your internet connection, then run the cell again. Occasionally the data source is momentarily busy; a retry usually resolves it.

**Times look wrong by an hour.** Confirm the location or time-zone setting you entered matches your actual site. The daylight saving rules follow the location you provide, so a mismatch there shifts the local times.

**Coverage percentages look low for every pass.** This usually means your area of interest is wide relative to the satellite's imaging strip, so no single pass can cover it fully. Try a smaller area, or accept that you will need to combine several passes.

**Excel shows odd characters or broken columns.** Open the CSV using Excel's own import option and choose the delimiter explicitly, rather than double-clicking the file.

---

## 🔍 How It Works, In Plain Language

Three ideas do all the heavy lifting.

First, satellites follow predictable paths. Once you know where a satellite is at one moment and how fast it is moving, you can work out where it will be hours or days later. The tool feeds this with orbit data refreshed from CelesTrak.

Second, each satellite photographs a strip of ground beneath it, not a single point. That strip is the swath. The tool compares the swath with your area of interest and reports the overlap as a percentage, so you can see at a glance whether a pass is a full capture or a glancing one.

Third, time is slippery. Universal time and local time differ, and local time itself shifts twice a year. The tool applies the correct time-zone and daylight saving rules for your location automatically, so the times you read are the times you actually experience.

Those three pieces, combined, turn a pile of orbital mathematics into a simple answer: here are the passes worth your attention, and here is when to be ready.

---

## 🤝 Getting Help and Sharing Feedback

The project page is the place to look for updates, report anything that is not working as expected, and ask questions. If a specific pass does not match what you observe in the field, that is valuable information — share it, because it helps improve the tool for everyone.

---

Keywords: acquisition-planning, celestrak, earth-observation, field-campaigns, geospatial, landsat, landsat-8, landsat-9, landsat-data, overpass-prediction, remote-sensing, satellite-tracking, sentinel-2, sgp4, tle