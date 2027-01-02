---
api_specs:
- filename: pdfshift-account-api-openapi.yml
  format: yaml
  label: PDFShift Account API
  slug: pdfshift-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-account-api-openapi.yml
- filename: pdfshift-convert-api-openapi.yml
  format: yaml
  label: PDFShift Convert API
  slug: pdfshift-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-convert-api-openapi.yml
- filename: pdfshift-credits-api-openapi.yml
  format: yaml
  label: PDFShift Credits API
  slug: pdfshift-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-credits-api-openapi.yml
- filename: pdfshift-details-api-openapi.yml
  format: yaml
  label: PDFShift Details API
  slug: pdfshift-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-details-api-openapi.yml
- filename: pdfshift-invoices-api-openapi.yml
  format: yaml
  label: PDFShift Invoices API
  slug: pdfshift-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-invoices-api-openapi.yml
- filename: pdfshift-logs-api-openapi.yml
  format: yaml
  label: PDFShift Logs API
  slug: pdfshift-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-logs-api-openapi.yml
- filename: pdfshift-templates-api-openapi.yml
  format: yaml
  label: PDFShift Templates API
  slug: pdfshift-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-templates-api-openapi.yml
- filename: pdfshift-usage-api-openapi.yml
  format: yaml
  label: PDFShift Usage API
  slug: pdfshift-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-usage-api-openapi.yml
- filename: pdfshift-api-keys-api-openapi.yml
  format: yaml
  label: PDFShift API Keys API
  slug: pdfshift-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-api-keys-api-openapi.yml
- filename: pdfshift-pricing-api-openapi.yml
  format: yaml
  label: PDFShift Pricing API
  slug: pdfshift-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-pricing-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: pdfshift.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 12:29:35 2027 GMT
  host: pdfshift.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 15 02:33:13 2027 GMT
  host: docs.pdfshift.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 07:51:36 2027 GMT
  host: api.pdfshift.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PDFShift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDFShift, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PDFShift
provider_slug: pdfshift
slug: pdfshift-domain-security
source_filename: pdfshift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdfshift.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:29:35 2027 GMT\n  hsts: false\n- host: docs.pdfshift.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 02:33:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pdfshift.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:51:36 2027 GMT\n  hsts: false\ndomains:\n- domain: pdfshift.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdfshift/security/pdfshift-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- PDF
- HTML to PDF
- Document Conversion
- Screenshots
- Chromium
- REST API
---
