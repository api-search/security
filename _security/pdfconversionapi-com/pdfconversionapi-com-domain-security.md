---
api_specs:
- filename: pdfconversionapi-com-account-api-openapi.yml
  format: yaml
  label: PDFConversionAPI Account API
  slug: pdfconversionapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfconversionapi-com/openapi/pdfconversionapi-com-account-api-openapi.yml
- filename: pdfconversionapi-com-conversions-api-openapi.yml
  format: yaml
  label: PDFConversionAPI Conversions API
  slug: pdfconversionapi-com-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfconversionapi-com/openapi/pdfconversionapi-com-conversions-api-openapi.yml
- filename: pdfconversionapi-com-service-api-openapi.yml
  format: yaml
  label: PDFConversionAPI Service API
  slug: pdfconversionapi-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfconversionapi-com/openapi/pdfconversionapi-com-service-api-openapi.yml
- filename: pdfconversionapi-com-stored-files-api-openapi.yml
  format: yaml
  label: PDFConversionAPI Stored files API
  slug: pdfconversionapi-com-stored-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfconversionapi-com/openapi/pdfconversionapi-com-stored-files-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pdfconversionapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 08:18:01 2027 GMT
  host: pdfconversionapi.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  3 08:13:56 2027 GMT
  host: api.pdfconversionapi.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PDFConversionAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDFConversionAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PDFConversionAPI
provider_slug: pdfconversionapi-com
slug: pdfconversionapi-com-domain-security
source_filename: pdfconversionapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdfconversionapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:18:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pdfconversionapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:13:56 2027 GMT\n  hsts: null\ndomains:\n- domain: pdfconversionapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdfconversionapi-com/security/pdfconversionapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- PDF
- Conversion
- Developers
---
