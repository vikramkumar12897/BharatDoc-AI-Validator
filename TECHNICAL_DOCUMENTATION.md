\# BharatDoc AI Validator

\## Technical Documentation



\*\*Version:\*\* 1.1.0  

\*\*Project Type:\*\* Intelligent GST Invoice Validation System  

\*\*Hackathon:\*\* FORGE 2027 – Great Lakes Institute of Management  

\*\*Track:\*\* Document Intelligence for Regulated Work



\---



\## 1. Project Overview



BharatDoc AI Validator is a document intelligence prototype designed to extract, process and validate GST invoice information from digital PDFs, scanned PDFs and image files.



It combines local document processing with Sarvam Vision Document AI to support invoice extraction and validation.



\## 2. System Architecture



The application consists of the following components:



1\. \*\*Frontend:\*\* HTML, CSS and JavaScript dashboard.

2\. \*\*Backend:\*\* Python FastAPI application.

3\. \*\*Document Extraction:\*\* PyPDF for digital PDFs.

4\. \*\*OCR Processing:\*\* Tesseract OCR for images and fallback processing.

5\. \*\*AI Document Processing:\*\* Sarvam Vision Document AI for scanned PDFs.

6\. \*\*Validation Engine:\*\* Python-based rule validation.

7\. \*\*Duplicate Detection:\*\* SHA-256 file hashing and invoice identity checks.

8\. \*\*Reporting:\*\* Downloadable PDF validation report.



\## 3. Technology Stack



| Technology | Purpose |

|---|---|

| Python | Backend programming |

| FastAPI | REST API framework |

| HTML/CSS/JavaScript | Dashboard |

| PyPDF | Digital PDF text extraction |

| Sarvam AI | Scanned PDF document extraction |

| Tesseract OCR | Image OCR |

| Pillow | Image processing |

| pdf2image | PDF-to-image conversion |

| python-dotenv | Environment configuration |

| Pandas / OpenPyXL | Data processing and spreadsheet support |



\## 4. System Workflow



1\. User uploads a PDF, JPG or PNG invoice.

2\. Backend identifies the document type.

3\. Digital PDF text is extracted locally.

4\. Scanned PDFs are processed using Sarvam Vision, with Tesseract as fallback.

5\. Image invoices are processed using Tesseract OCR.

6\. Extracted text is passed to the invoice field extraction logic.

7\. GST-related validation checks are performed.

8\. Duplicate detection is applied.

9\. Results are displayed on the dashboard.

10\. User can download a PDF validation report.



\## 5. Data Extraction



The system extracts the following invoice fields:



\- Invoice number

\- Invoice date

\- Vendor name and GSTIN

\- Buyer name and GSTIN

\- Place of supply

\- Subtotal

\- CGST

\- SGST

\- IGST

\- Total amount

\- Available line-item details



Extracted information is rule-based and should be reviewed before business use.



\## 6. Validation Engine



The prototype performs checks involving:



\- Vendor GSTIN format

\- Buyer GSTIN format

\- Invoice number availability

\- Invoice date availability

\- Subtotal and tax calculations

\- Total invoice amount consistency

\- Duplicate invoice identification



Validation results are displayed as pass/fail checks.



\## 7. Duplicate Detection



Two approaches are implemented:



\*\*Exact Duplicate Detection:\*\* SHA-256 hashing is used to identify identical uploaded files.



\*\*Invoice-Level Duplicate Detection:\*\* Invoice identity information, including invoice number and vendor GSTIN, is used to identify potential duplicate invoices.



\## 8. Sarvam Vision Integration



Sarvam Vision Document AI is integrated for scanned PDF extraction.



Processing steps:



1\. Read the uploaded PDF content.

2\. Initialize the Sarvam AI client using the API key stored in environment variables.

3\. Submit the document for parsing.

4\. Check processing status.

5\. Retrieve the completed extraction result.

6\. Convert extracted text into the application's invoice-processing workflow.



Digital PDFs are processed locally first to reduce unnecessary API usage.



\## 9. API Endpoints



| Endpoint | Method | Purpose |

|---|---|---|

| `/` | GET | Dashboard |

| `/docs` | GET | API documentation |

| `/history` | GET | Invoice history |

| `/extract-data/{filename}` | GET | Extract invoice information |



Additional endpoints are documented through the FastAPI Swagger interface.



\## 10. Error Handling



The application includes handling for:



\- Unsupported file formats

\- Missing or unreadable documents

\- PDF extraction failures

\- OCR processing failures

\- Sarvam processing errors

\- Empty extraction results

\- Invalid file paths



\## 11. Configuration and Installation



\### Requirements



\- Python

\- Tesseract OCR

\- Poppler for scanned PDF fallback processing

\- Sarvam AI API key



\### Installation



```bash

python -m venv venv

```



Activate the virtual environment on Windows:



```bash

venv\\Scripts\\activate

```



Install dependencies:



```bash

pip install -r requirements.txt

```



Configure the `.env` file:



```env

SARVAM\_API\_KEY=your\_api\_key\_here

```



Run the application:



```bash

uvicorn main:app --reload

```



Open the dashboard:



```text

http://127.0.0.1:8000

```



API documentation:



```text

http://127.0.0.1:8000/docs

```



\## 12. Testing



The prototype has been tested with synthetic invoice documents.



| Test | Result |

|---|---|

| Digital PDF extraction | Successful |

| Image OCR extraction | Successful |

| Scanned PDF Sarvam extraction | Successful |

| Invoice field extraction | Successful |

| GST validation | Successful |

| Duplicate detection | Successful |

| Dashboard invoice processing | Successful |



These results reflect prototype testing and do not represent production certification.



\## 13. Limitations



\- OCR accuracy depends on document quality.

\- Extracted fields may require manual review.

\- Complex invoice layouts may need additional parsing rules.

\- Sarvam Vision requires API access and internet connectivity.

\- Validation rules are prototype-level checks and are not a substitute for official GST verification.



\## 14. Future Improvements



\- Support for additional Indian invoice formats.

\- Improved extraction accuracy.

\- Advanced validation rules.

\- Better handling of multi-page invoices.

\- Enhanced audit trails.

\- Performance and cost benchmarking.

\- Production deployment and security enhancements.



\---



\*\*Project:\*\* BharatDoc AI Validator  

\*\*Version:\*\* 1.1.0  

\*\*Purpose:\*\* Intelligent GST Invoice Extraction and Validation

