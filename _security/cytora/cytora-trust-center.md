---
certification_count: 3
certifications:
- ISO/IEC 27001:2022
- ISO/IEC 27001:2013
- ISO/IEC 42001:2023
description: ''
kind: trust-center
layout: security
name: Cytora Trust Center
name_suffix: Trust Center
overview: Cytora maintains a public trust center documenting ISO/IEC 27001:2022, ISO/IEC 27001:2013, and ISO/IEC 42001:2023 compliance.
provider_name: Cytora
provider_slug: cytora
slug: cytora-trust-center
source_filename: cytora-trust-center.yml
source_heading: Trust Center
source_url: ''
source_yaml: "generated: '2026-07-25'\nmethod: searched\nprobe: true\nurl: https://trust.cytora.com/\nplatform: vanta\nnote: >-\n  trust.cytora.com returns HTTP 200 but renders entirely client-side from Vanta,\n  so the automated keyword probe (0-working/probe-security-programs.py) recorded\n  no hit. The trust center is real — confirmed by the page metadata and the Vanta\n  asset host — and its certifications are independently verifiable from the\n  signed certificate PDFs Cytora publishes on its own website footer.\nsource: [\"https://trust.cytora.com/\",\"https://cytora.com/\" ]\ncertifications:\n- \"ISO/IEC 27001:2022\"\n- \"ISO/IEC 27001:2013\"\n- \"ISO/IEC 42001:2023\"\ndata_protection:\n  privacy_policy: https://cytora.com/privacy-policy\n  cookie_policy: https://cytora.com/cookie-policy\n  contact: dataprotection@cytora.com\nevidence:\n- source: https://trust.cytora.com/\n  status: 200\n  kind: trust center (Vanta), client-side rendered\n  keywords: [trust center, security, compliance]\n\
  - source: https://cytora.com/ (footer \"ISO Certificate\" link)\n  status: 200\n  kind: signed certificate PDFs, read directly\ngaps:\n- No SOC 2 report referenced on any anonymously readable surface.\n- No penetration-test summary, subprocessor list or uptime SLA published anonymously.\n"
source_yaml_url: https://artifacts.apis.io/cytora/security/cytora-trust-center.yml
summary_line: ISO/IEC 27001:2022, ISO/IEC 27001:2013, ISO/IEC 42001:2023
tags:
- Insurance
- United Kingdom
- Insurtech
- Commercial Insurance
- Underwriting
- Claims
- Risk Data
- Property and Casualty
- Reinsurance
- Brokerage
- Submission Intake
- Document AI
trust_url: https://trust.cytora.com/
---
