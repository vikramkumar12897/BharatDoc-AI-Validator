\# BharatDoc AI Validator



\*\*GST Invoice Extraction \& Validation Dashboard\*\*



A Document Intelligence prototype designed to extract important information from GST invoices, validate invoice details, and detect duplicate documents.



\*\*Version:\*\* Prototype v1.0

![BharatDoc AI Validator Dashboard](screenshots/dashboard.png)

\## Project Overview



BharatDoc AI Validator is a document intelligence application that helps process GST invoice documents through automated text extraction, structured data extraction, validation rules, and duplicate detection.



The current prototype uses PDF text extraction and rule-based validation.



\## Key Features



\- PDF invoice upload and processing.

\- Invoice number and date extraction.

\- Vendor and buyer information extraction.

\- GSTIN extraction and format validation.

\- Subtotal, CGST, SGST and IGST extraction.

\- GST amount and invoice total validation.

\- Seven automated invoice validation checks.

\- Exact duplicate detection using SHA-256.

\- Semantic duplicate detection using invoice number and vendor GSTIN.

\- Invoice history dashboard.

\- PDF validation report.



\## Technology Stack



\- Python

\- FastAPI

\- Uvicorn

\- HTML, CSS and JavaScript

\- PyPDF

\- Regular Expressions

\- Pandas

\- OpenPyXL

\- Python-Dotenv



\## Application Workflow



1\. Upload a GST invoice PDF.

2\. Extract invoice text.

3\. Identify invoice and GST details.

4\. Validate GSTIN format and invoice amounts.

5\. Check for exact and semantic duplicates.

6\. Display validation results on the dashboard.

7\. Review invoice history and validation report.



\## Validation Checks



The prototype performs seven checks:



1\. Invoice number is present.

2\. Vendor GSTIN is present.

3\. Vendor GSTIN format is valid.

4\. Subtotal and total amount are present.

5\. Tax structure is valid.

6\. Invoice amounts are non-negative.

7\. Invoice total matches the tax calculation.



\## Installation and Setup



\### 1. Clone the repository



```bash

git clone https://github.com/vikramkumar12897/BharatDoc-AI-Validator.git

cd BharatDoc-AI-Validator

```



\### 2. Create a virtual environment



```bash

python -m venv venv

```



\### 3. Activate the virtual environment



Windows:



```bash

venv\\Scripts\\activate

```



\### 4. Install dependencies



```bash

pip install fastapi uvicorn python-dotenv python-multipart requests pandas openpyxl pypdf

```



\### 5. Run the application



```bash

uvicorn main:app --reload

```



\### 6. Open the dashboard



http://127.0.0.1:8000



API documentation:



http://127.0.0.1:8000/docs



\## Current Prototype Status



\- PDF text extraction: Implemented.

\- GST invoice data extraction: Implemented.

\- Seven validation checks: Tested successfully.

\- Exact duplicate detection: Tested successfully.

\- Semantic duplicate detection: Tested successfully.

\- Invoice history: Implemented.

\- PDF validation report: Implemented.



\## Current Limitations



\- Scanned PDF and image OCR is not yet implemented.

\- Current extraction is rule-based, not a fully AI-powered extraction pipeline.

\- BharatGen Patram 1.5 API integration is planned, subject to API access.

\- Invoice history currently uses local file storage rather than a database.

\- GSTIN format validation does not verify GSTIN authenticity.



\## Future Enhancements



\- Integrate BharatGen Patram 1.5 for document intelligence.

\- Add OCR support for scanned invoices and images.

\- Improve structured invoice data extraction.

\- Introduce database-backed invoice history.

\- Enhance error handling and document security.



\## Disclaimer



This application is an experimental document intelligence prototype. Its automated checks are preliminary and do not replace professional accounting, tax, or GST compliance verification.



\---



\*\*Developed for FORGE 2027 – Document Intelligence Track.\*\*





