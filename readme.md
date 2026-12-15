# File A → File B Extractor (Bevilles Cost Sheet Generator)

**Live App:** [https://bevilles-linesheet-from-dcb.streamlit.app/](https://bevilles-linesheet-from-dcb.streamlit.app/)

---

## 1. Overall Purpose

This web app automates the creation of individual jewelry **Cost Sheet** Excel files (**File B**) from a single master Excel workbook (**File A**, such as a `DCB` sheet).

Instead of manually copying style details, metals, findings, stone weights, and product images one by one into `template.xlsx`, you upload **File A** once and download a single `.zip` folder containing a ready-to-use Excel file for every style.

---

## 2. How Information Flows

When you upload **File A** and click **Generate ZIP**, the app processes each style through the following steps:

```text
[ File A (.xlsx / .xlsm) ]
          │
          ▼
1. Scans for every "New style #" header (prefers the "DCB" tab)
          │
          ├──► Style Info (Cols C–F) ───────► Header cells (D9:D11, E18) & Category (C58)
          │
          ├──► Product Image (Col G) ───────► Placed at cell T7
          │
          ├──► Metal & Finding Rows (Cols H–L)
          │       ├── Col J == "COMP" ──────► Metal rows (starts at Row 18; 12% loss if Silver, else 10%)
          │       └── Other rows ───────────► Finding rows (starts at Row 26)
          │
          └──► Stone Rows (Cols M–AA)
                  ├── Col R >= 0.18 ────────► Centre Stones (starts at Row 34)
                  └── Col R < 0.18 ─────────► Side Stones (starts at Row 40; LAB if style starts with "L", else NAT)
          │
          ▼
2. Translates codes using `mappings.json` (Shape, Stone, Category, Metal)
          │
          ▼
[ styles_output.zip ] ──► Contains `<Style_No>.xlsx` for each style + Summary & Warnings

```



---

## 3. How to Use the App

### Step 1: Open the App & Check Mappings

1. Open [https://bevilles-linesheet-from-dcb.streamlit.app/](https://bevilles-linesheet-from-dcb.streamlit.app/).
2. Go to the **Mappings** tab if you need to add or update how codes from File A convert into File B options:
* **Shape Mappings:** Maps shape codes (e.g., `RND` → `ROUND BRILLIANT`).
* **Stone Mappings:** Maps centre stone codes from Column P.
* **Category Mappings:** Maps jewelry categories (e.g., `RING` → `Ring`).
* **Metal Mappings:** Maps combinations of **Column H** (karat/purity) and **Column I** (color) to a target metal name (e.g., `9` + `W` → `9 K WHITE`).


3. Click the **Save** button under any table you edit.



### Step 2: Upload File A & Generate Files

1. Go to the **Extract & Generate** tab.
2. Click **Browse files** and upload your `.xlsx` or `.xlsm` master file (**File A**).
3. Click **Generate ZIP**.
4. Review the **Summary Table** showing how many stones, metals, findings, and images were extracted for each style.
5. Click **Download All (ZIP)** to download `styles_output.zip`.



### Step 3: Check Warnings (If Any)

If the app finds any codes in File A that are not yet in your mapping tables, it will display a **Warnings / Unmapped Values** list below the download button. Add those missing values in the **Mappings** tab and re-run if needed.

---

## 4. Key Rules & Automation Logic

* **Sheet Selection:** Automatically reads the `"DCB"` sheet if present; otherwise, it uses the first active sheet in File A and writes into the `"COST SHEET"` tab of `template.xlsx`.


* **Date Stamp:** Automatically inserts today's date (`DD-MM-YYYY`) into cell `M10` of every generated sheet.


* **Metal Loss Calculation:** Automatically sets metal loss in Column I to `12%` (`0.12`) if the metal contains `"silver"`, and `10%` (`0.10`) for all other metals.


* **Lab vs. Natural Side Stones:** Automatically labels side stones as `DIAMOND (LAB)` when the Style Number starts with `"L"`, and `DIAMOND (NAT)` for all other style numbers.


* **Image Handling:** Supports both standard floating images placed over Column G and modern Excel in-cell images.



---

## 5. Project Files Overview

| File | Purpose |
| --- | --- |
| `app.py` | The Streamlit user interface with two tabs: **Extract & Generate** and **Mappings**. |
| `extractor.py` | Core logic that reads File A, splits stones/metals/findings, extracts images, populates `template.xlsx`, and builds the ZIP file. |
| `template.xlsx` | The blank File B Cost Sheet template (`COST SHEET` tab) used to generate each style workbook. |
| `mappings.json` | Stores custom lookup rules for Shape, Stone, Category, and Metal conversions. |
| `requirements.txt` | Lists Python dependencies (`streamlit`, `openpyxl`, `pandas`, `Pillow`). |
| 

 |  |

---

## 6. Running Locally (Optional)

If you want to run the app on your own computer instead of Streamlit Cloud:

1. **Install dependencies:**
```bash
pip install -r requirements.txt

```


2. **Start the Streamlit server:**
```bash
streamlit run app.py

```


3. Ensure `template.xlsx` and `mappings.json` stay in the same root folder as `app.py` and `extractor.py`.