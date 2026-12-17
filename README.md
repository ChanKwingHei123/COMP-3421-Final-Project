# DataCanvas: Client-Side Exploratory Data Analysis Studio
### COMP3421 Web Application Design and Development — Final Project
**Author:** Chan Kwing Hei (Student ID: 25128829D)  
**Course Route:** AI Vibe coding route<br>
**Deployment Link:** [https://github.io](https://github.io) 

---

## 📋 Project Overview
**DataCanvas** is a browser-based front-end application for exploring CSV and JSON datasets. Users can load a file from their device or choose a built-in Iris sample, review dataset summaries, create charts, filter rows, and export results.

The application does not have a back-end server, database, or project API. Dataset files are read and processed in the browser. Papa Parse and Chart.js are loaded from a CDN, so the browser may contact the CDN to retrieve those libraries.


### 🌟 Key Features

- **CSV and JSON file loading:** Select a supported file or drag and drop it into the upload area.
- **Iris sample dataset:** Load example data to explore the application without preparing a file.
- **Dataset profiling:** View row count, column count, inferred feature types, and missing-cell count.
- **Descriptive statistics:** Review mean, median, standard deviation, Q1, Q3, and IQR for numeric columns.
- **Interactive charts:** Create frequency/bar, line, and scatter charts using Chart.js.
- **Filtering:** Filter rows by a selected column, condition, and value.
- **Export:** Download active rows as CSV and the current chart as PNG.
- **Theme toggle:** Switch between light and dark display modes.

---

## 🛠️ Technology Stack and Architecture

- **Interface:** HTML5 and CSS3, with responsive layout styling.
- **Application logic:** JavaScript for file handling, data preparation, statistics, filtering, and rendering.
- **CSV processing:** Papa Parse 5.4.1, loaded from jsDelivr.
- **Charts:** Chart.js 4.4.1, loaded from jsDelivr.
- **Browser APIs:** File API, FileReader, Blob, object URLs, and Canvas through Chart.js.

The application is implemented as a single HTML page with its CSS and JavaScript embedded in the document. It stores the original and filtered records in browser memory while the page is open. It does not save datasets to a database or upload them to a project back-end.

---

## 🚀 Installation and Local Use

No back-end server, database configuration, or `npm install` is required.

### Prerequisites

- A modern web browser with JavaScript enabled.
- Internet access to load Papa Parse and Chart.js from the CDN, unless the libraries are hosted locally.

### Steps

1. Download or clone the project repository.
2. Open `index.html` in a browser. A local development server can also be used.
3. Click **Load Iris Dataset** to try the sample, or upload a `.csv` or `.json` file.
4. Use the chart and filter controls to explore the data.
5. Export filtered data as CSV or the current chart as PNG.

---

## 🧪 Testing

Test the application by trying the Iris sample and valid CSV and JSON files. Also check invalid files, filtering and reset, chart selection, CSV and PNG export, theme switching, and the layout at a narrow viewport.

Record the browser, operating system, and actual test results in the project report. The greater-than filter currently has a known issue: its HTML option value does not match the value checked by the filtering function, so it may perform equality filtering instead. This should be corrected and tested before relying on that option.

---

## ⚠️ Limitations

- Type inference examines up to the first 100 rows.
- Numeric values represented as strings in JSON may be treated as categorical.
- Scatter plots require numeric values on both axes.
- Quartiles use a simplified calculation method.
- Large datasets may affect browser performance because the data is held in memory.
- Papa Parse and Chart.js may not be available if their CDN cannot be reached.

---

## 🤖 AI Use Declaration

I selected the **AI Vibe Coding Route**. AI tools used: **[insert the tool or tools used]**. They assisted with **[describe the parts of the application code that were generated or modified]**. I reviewed and tested the submitted work and take responsibility for its contents.

AI was also used to help prepare project documentation where applicable. This declaration should be edited to match the assistance actually used and the course’s reporting requirements.

---

## 📚 Third-Party Libraries

- [Papa Parse](https://www.papaparse.com/)
- [Chart.js](https://www.chartjs.org/)



