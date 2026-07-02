# Automated-Dance-Tournament-Parser
Automated Python ETL pipeline using RegEx and Pandas to extract, clean, and convert unstructured Word tournament protocols into a SQL-ready database.
# 🕺 Automated Dance Tournament Data Pipeline (Python ETL)

## 📌 Project Overview
This Python-based Data Engineering project automates the extraction, transformation, and consolidation of unstructured ballroom dance tournament protocols (Microsoft Word `.docx` format) into a clean, unified, and SQL-ready relational database (`.csv`).

The script processes raw documents, bypasses temporary system locks, audits data metrics dynamically via Regular Expressions (RegEx), and builds structured tracking models for categories, judges, and dancer placements.

## ⚙️ How the ETL Pipeline Works:
1. **Extraction (Data Ingestion):** Scans a designated local directory for tournament files, filters out Word temporary files (`~$`), and extracts text blocks from paragraphs and deeply nested document tables using `python-docx`.
2. **Transformation (Data Cleansing & RegEx):**
   * Uses case-insensitive **Regular Expressions (RegEx)** to target specific competition categories (e.g., "Adults" / "Дорослі").
   * Performs advanced string manipulation to isolate metadata, extracting dates, locations, participant metrics, and cleanly splitting chief judge credentials from formatting noise.
   * Leverages a dynamic sliding text window to look for continuous indexes, programmatically discovering where tournament registration headers end and physical dancer records begin.
3. **Loading (Database Storage):** Maps the processed data lists into a tabular structure via **Pandas** and exports a structured, database-ready CSV file with `utf-8-sig` encoding to prevent encoding corruption.

## 🛠️ Tech Stack & Programming Concepts Demonstrated:
- **Language:** Python
- **Libraries:** `pandas`, `python-docx`, `re` (Regular Expressions), `os` (File-system engineering).
- **Concepts:** ETL Pipelines, Data Extraction, Text Mining, Pattern Matching, Exception Handling, Automation.

## 📁 Repository Structure:
- `dance_parser.py` — Core Python automated ETL pipeline script.
- `README.md` — Technical project documentation and description.

## 🚀 How to Run
1. Place your target `.docx` tournament files inside a folder named `dance_word_files` on your Desktop.
2. Install dependencies:
   ```bash
   pip install pandas python-docx
