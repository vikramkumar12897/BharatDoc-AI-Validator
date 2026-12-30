# BharatDoc AI Validator



**GST Invoice Extraction & Validation Dashboard**



A document intelligence prototype designed to extract important information from GST invoices, validate invoice details, and detect duplicate documents.



**Version:** Prototype v1.1.0



## Project Overview



BharatDoc AI Validator is a document processing application that helps automate GST invoice information extraction, validation, and duplicate detection.



The current prototype supports PDF text extraction and OCR-based processing of scanned invoice images, followed by rule-based validation.



## Key Features



- PDF invoice upload and processing.

- OCR support for scanned invoice images using Tesseract.

- Invoice number and date extraction.

- Vendor and buyer information extraction.

- GSTIN extraction and format validation.

- Subtotal, CGST, SGST and IGST extraction.

- GST amount and invoice total validation.

- Seven automated invoice validation checks.

- Exact duplicate detection using SHA-256.

- Semantic duplicate detection using invoice number and vendor GSTIN.

- Invoice history dashboard.

- Printable PDF validation report.



## Technology Stack



- Python

- FastAPI

- Uvicorn

- HTML, CSS and JavaScript

- PyPDF

- Tesseract OCR

- pdf2image and Poppler

- Regular Expressions

- Pandas

- OpenPyXL

- Python-Dotenv



## Application Workflow



1. Upload a GST invoice PDF or supported image.

2. Extract invoice text using PDF extraction or OCR.

3. Identify invoice and GST details.

4. Validate GSTIN format and invoice amounts.

5. Check for exact and semantic duplicates.

6. Display extracted information and validation results.

7. Review invoice history and print the validation report.



## Validation Checks



The prototype performs seven checks:



1. Invoice number is present.

2. Vendor GSTIN is present.

3. Vendor GSTIN format is valid.

4. Subtotal and total amount are present.

5. Tax structure is valid.

6. Invoice amounts are non-negative.

7. Invoice total matches the tax calculation.



## Installation and Setup



### 1. Clone the repository



```bash

git clone https://github.com/vikramkumar12897/BharatDoc-AI-Validator.git

cd BharatDoc-AI-Validator

```



### 2. Create a virtual environment



```bash

python -m venv venv

```



### 3. Activate the virtual environment



Windows:



```bash

venv\\Scripts\\activate

```



### 4. Install dependencies



```bash

pip install fastapi uvicorn python-dotenv python-multipart requests pandas openpyxl pypdf pdf2image pytesseract pillow

```



### 5. Configure OCR dependencies



Install Tesseract OCR and Poppler on your system and configure their paths if they are not automatically detected.



### 6. Run the application



```bash

uvicorn main:app --reload

```



### 7. Open the dashboard



Dashboard: http://127.0.0.1:8000



API documentation: http://127.0.0.1:8000/docs



## Current Prototype Status



- PDF text extraction: Implemented and tested.

- Scanned invoice OCR: Implemented and tested.

- GST invoice data extraction: Implemented and tested.

- Seven validation checks: Tested successfully.

- Exact duplicate detection: Tested successfully.

- Invoice history: Implemented.

- Printable PDF validation report: Implemented.



## Current Limitations



- Extraction uses a combination of OCR and rule-based logic.

- Complex invoice layouts may require additional extraction rules.

- BharatGen Patram 1.5 API integration is planned, subject to API access.

- Invoice history currently uses local file storage rather than a database.

- GSTIN format validation does not verify GSTIN authenticity.



## Future Enhancements



- Integrate BharatGen Patram 1.5 for document intelligence.

- Improve structured invoice data extraction.

- Introduce database-backed invoice history.

- Enhance error handling and document security.

- Improve support for different invoice layouts.



## Disclaimer



This application is an experimental document intelligence prototype. Its automated checks are preliminary and do not replace professional accounting, tax, or GST compliance verification.



---



**Developed for FORGE 2027 – Document Intelligence Track.**

