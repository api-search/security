---
api_specs:
- filename: pdf-co-barcodes-api-openapi.yml
  format: yaml
  label: PDF.co Barcodes API
  slug: pdf-co-barcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-co/openapi/pdf-co-barcodes-api-openapi.yml
- filename: pdf-co-document-file-system-api-openapi.yml
  format: yaml
  label: PDF.co Document, File & System API
  slug: pdf-co-document-file-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-co/openapi/pdf-co-document-file-system-api-openapi.yml
- filename: pdf-co-editing-api-openapi.yml
  format: yaml
  label: PDF.co Editing API
  slug: pdf-co-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-co/openapi/pdf-co-editing-api-openapi.yml
- filename: pdf-co-excel-conversion-api-openapi.yml
  format: yaml
  label: PDF.co Excel Conversion API
  slug: pdf-co-excel-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-co/openapi/pdf-co-excel-conversion-api-openapi.yml
- filename: pdf-co-extraction-api-openapi.yml
  format: yaml
  label: PDF.co Extraction API
  slug: pdf-co-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-co/openapi/pdf-co-extraction-api-openapi.yml
- filename: pdf-co-find-search-api-openapi.yml
  format: yaml
  label: PDF.co Find & Search API
  slug: pdf-co-find-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-co/openapi/pdf-co-find-search-api-openapi.yml
- filename: pdf-co-forms-api-openapi.yml
  format: yaml
  label: PDF.co Forms API
  slug: pdf-co-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-co/openapi/pdf-co-forms-api-openapi.yml
- filename: pdf-co-pages-api-openapi.yml
  format: yaml
  label: PDF.co Pages API
  slug: pdf-co-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-co/openapi/pdf-co-pages-api-openapi.yml
- filename: pdf-co-pdf-conversion-api-openapi.yml
  format: yaml
  label: PDF.co PDF Conversion API
  slug: pdf-co-pdf-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-co/openapi/pdf-co-pdf-conversion-api-openapi.yml
- filename: pdf-co-pdf-merging-splitting-api-openapi.yml
  format: yaml
  label: PDF.co PDF Merging & Splitting API
  slug: pdf-co-pdf-merging-splitting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-co/openapi/pdf-co-pdf-merging-splitting-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pdf.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  7 07:22:57 2027 GMT
  host: www.pdf.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:27:13 2027 GMT
  host: pdf.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 21 00:15:33 2027 GMT
  host: docs.pdf.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PDF.co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDF.co, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PDF.co
provider_slug: pdf-co
slug: pdf-co-domain-security
source_filename: pdf-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pdf.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:22:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: pdf.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:27:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.pdf.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 00:15:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pdf.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdf-co/security/pdf-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- Document Automation
- Artificial Intelligence
- OCR
- Invoice Parsing
- Document Parsing
- Conversion
- Forms
- Barcodes
- E-Signature
---
