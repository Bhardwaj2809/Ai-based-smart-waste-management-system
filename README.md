# AI-Based Smart Waste Management System

A browser-based prototype for analyzing smart-bin fill levels, predicting likely overflow, prioritizing collection, recording citizen complaints, and comparing overflow counts with and without the system.

## Features

- Upload a CSV containing bin information
- Estimate each bin's fill level 15 percent ahead
- Assign Low, High, or Very High collection priority
- Elevate the priority of bins with active citizen complaints
- Compare overflow counts without and with the prediction system
- Display an overflow comparison chart with Chart.js

## Dataset Format

`dataset.csv` demonstrates the expected input format:

```csv
Bin ID,Location,Current Fill (%),Time (Hour)
1,Market Area,78,10
2,Residential A,45,9
```

The first three columns are read by `script.js`: bin ID, location, and current fill percentage.

## Run Locally

Open `index.html` directly or serve the directory locally:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000`, upload the CSV file, and submit bin complaints.

## Project Structure

- `index.html` - Page layout and controls
- `style.css` - Styling
- `script.js` - CSV processing, priority logic, complaints, and chart rendering
- `dataset.csv` - Example bin dataset
- `Report + paper.pdf` - Report or paper
- `SMART CITIES REPORT 22BCE2866.docx` - Supporting report
- `Ppt.pptx` - Presentation

## Priority Logic

- **Very High**: bin has a complaint and predicted fill is at least 80 percent
- **High**: bin has a complaint or predicted fill is at least 80 percent
- **Low**: predicted fill is below 80 percent

## Current Scope

This is an educational frontend prototype. Bin data is uploaded as a CSV, predictions are a fixed 15-percent fill increase, no backend or database is included, and complaints are kept only in browser memory.