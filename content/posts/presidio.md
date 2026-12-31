---
title: "Open Source Friday #31 - presidio"
date: "2026-11-06"
layout: "post"
tags:
    - "security"
    - "OSF"
---

Presidio helps to ensure sensitive data is properly managed and governed. It provides fast identification and anonymization modules for private entities in text such as credit card numbers, names, locations, social security numbers, bitcoin wallets, US phone numbers, financial data and more.

(PII - Personally Identifiable Information)

Couple of features: 
- Predefined or custom PII recognizers leveraging Named Entity Recognition, regular expressions, rule based logic and checksum with relevant context in multiple languages.
- Options for connecting to external PII detection models.
- Multiple usage options, from Python or PySpark workloads through Docker to Kubernetes.
- Customizability in PII identification and de-identification.
- Module for redacting PII text in images (standard image types and DICOM medical images).

A couple of modules include 
- Analyzer -  PII identification in text
- Anonymizer - De-identify detected PII entities using different operators
- Image Redacter - Redact PII entities from images using OCR and PII identification
- Structurer - PII identification in structured/semi-structured data

It was originally developed by Microsoft, and now being maintained by the Data Privacy Stack organization. 

Repository Link: https://github.com/data-privacy-stack/presidio
Documentation: https://presidio.dataprivacystack.org