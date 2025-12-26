# AI-Powered Account Deduplication Tool

An automated Python tool designed to identify and group duplicate business accounts across large datasets using hybrid AI logic. This tool leverages the Gemini 2.0 Flash API for intelligent entity resolution, combined with local fallback logic to ensure high-speed processing and accuracy.

## 🚀 Project Overview

Managing customer data often results in duplicate entries due to variations in naming conventions (e.g., "Adidas UK Ltd" vs. "Shop Adidas"). Traditional fuzzy matching often fails to capture these semantic similarities.

This tool solves that problem by:

1. **Ingesting** raw Excel/CSV data containing Account Names and Websites.
2. **Processing** data through a hybrid pipeline (AI + Regex) to extract the core brand entity.
3. **Grouping** duplicates based on the Normalized Brand Name + Billing Country.
4. **Outputting** a clean file with all original columns preserved and duplicates flagged.

## ✨ Key Features

* **Hybrid Intelligence:** Uses Google's Gemini 2.0 Flash API for complex semantic matching, with an instant Regex fallback for high-speed processing of simple cases.
* **Fail-Safe Architecture:** Includes a "Fail Fast" mechanism that switches to local logic immediately if the API times out or returns invalid data, preventing script hangs.
* **Smart Caching:** Saves progress locally (`.json` cache). If the script stops, it resumes exactly where it left off without re-processing known items.
* **Data Preservation:** Processes the input file while preserving **all** original columns, appending duplicate flags to the end of the file.
* **Nuclear Cleaning:** Aggressively normalizes website URLs (removing TLDs, subdomains, and protocols) to find hidden matches.

## 🛠️ Technology Stack

* **Language:** Python 3.x
* **Libraries:**
* `pandas` & `openpyxl` (Data manipulation)
* `requests` (API communication)
* `tqdm` (Progress tracking)
* `re` & `ast` (Advanced text parsing)


* **AI Model:** Gemini 2.0 Flash (via REST API)

## 📋 Prerequisites

* Python 3.8 or higher.
* A valid Google AI Studio API Key.

## ⚙️ Installation

1. **Clone the repository:**
```bash
git clone https://github.com/yourusername/entity-deduplication-tool.git
cd entity-deduplication-tool

```


2. **Install dependencies:**
```bash
pip install pandas requests openpyxl tqdm

```


3. **Configuration:**
Open the script and set your API Key:
```python
API_KEY = "YOUR_API_KEY_HERE"
INPUT_FILE = "Your_Input_File.xlsx"

```



## 🚀 Usage

1. Place your raw data file in the root directory.
2. Run the script:
```bash
python deduplicate.py

```


3. The script will:
* Auto-detect input file columns.
* Show a progress bar for batch processing.
* Generate a final report named `ai_cleaned_hybrid.csv`.



## 🛡️ Logic Breakdown

The tool determines duplicates using the following logic:

1. **Normalization:** "Adidas UK Ltd"  **Adidas**
2. **Grouping:** Groups entries that share the same **Normalized Name** AND **Billing Country**.
3. **Flagging:** If a group contains more than one entry, all members of that group are flagged as `TRUE` in the `Is_Duplicate` column.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://www.google.com/search?q=LICENSE) file for details.

---

**Disclaimer:** This tool processes data using third-party APIs. Ensure all data processed complies with your organization's data privacy policies.
