# CRM Metadata Cleaning & Standardisation

This project focuses on cleaning and enriching CRM-style contact records to produce a consistent metadata framework.

The raw dataset was synthetically generated to mimic real-world CRM inconsistencies—including mixed date formats, inconsistent casing, diverse job titles, varied company names, missing values, and minor encoding errors.

---

## 1. Project Overview

CRM systems typically store raw fields such as names, job titles, locations, companies, and engagement history.

However, raw CRM data is often messy, inconsistent, and difficult to analyse directly.

**Metadata** adds structure and meaning on top of raw fields.

This project focuses on building that foundation by cleaning the raw dataset and extracting consistent metadata fields.

---

## 2. Dataset Source

The dataset (`crm_contacts.csv`) was generated synthetically to resemble CRM data from global life sciences organisations.  
It includes 100 contacts with:

- names
- emails (some missing)
- job titles
- company names
- interest areas
- engagement types
- locations
- last interaction dates
- intentionally noisy/realistic formatting

No proprietary or personal real-world data was used.

---

## 3. Data Issues Identified

During the initial audit, several inconsistencies were found:

- mixed date formats (`YYYY-MM-DD` and `YYYY/MM/DD`)
- encoding issues in some locations (`S√£o Paulo` etc.)
- inconsistent company name casing
- whitespace and formatting inconsistencies
- missing emails, interest areas, and engagement types
- repeated job titles with different forms
- lack of structured metadata fields

These reflect common CRM data quality problems.

---

## 4. Cleaning Methods Applied

Cleaning was carried out in Google Colab using Python and Pandas.  
Key transformations included:

### **Data formatting**

- stripping whitespace
- converting emails to lowercase
- standardising company name casing
- normalising date formats
- fixing encoding issues where appropriate

### **Handling missing values**

- keeping missing emails
- filling missing interest/engagement fields with `"Unknown"`
- preserving None values for analysis

### **Deduplication**

- removing duplicate rows where necessary

### **Audit after cleaning**

- checked column consistency
- verified formatting
- validated date conversion
- inspected random samples for correctness

The result is a stable, clean dataset ready for metadata extraction and LLM analysis.

---

## 5. Metadata Extraction

After cleaning, the following metadata fields were generated:

### **• `seniority_level`**

Derived from job titles (e.g., Senior, Manager, Executive, Associate).

### **• `role_category`**

Grouped job titles into categories such as:  
Data & Analytics, Machine Learning, Bioinformatics, Cloud/Infrastructure, Ethics, Regulatory, Project Management, Other.

### **• `industry`**

Mapped company names to sectors:  
Pharma, Biotech, AI Research, Academia, Nonprofit, Government Research, Consortium.

### **• `region`**

Derived from location (e.g., UK, Europe, North America, APAC, LATAM, Africa, Other).

---

## 6. Tools Used

- **Python**
- **Pandas**
- **Google Colab**

---
