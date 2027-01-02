---
api_specs:
- filename: safetydatasheetapi-v1-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI v1 API
  slug: safetydatasheetapi-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-v1-api-openapi.yml
- filename: safetydatasheetapi-account-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Account API
  slug: safetydatasheetapi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-account-api-openapi.yml
- filename: safetydatasheetapi-bulk-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Bulk API
  slug: safetydatasheetapi-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-bulk-api-openapi.yml
- filename: safetydatasheetapi-extraction-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Extraction API
  slug: safetydatasheetapi-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-extraction-api-openapi.yml
- filename: safetydatasheetapi-website-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Website API
  slug: safetydatasheetapi-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-website-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: safetydatasheetapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 19:51:56 2027 GMT
  host: safetydatasheetapi.com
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
- cert_expires: Feb  7 16:15:10 2027 GMT
  host: api.safetydatasheetapi.com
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
name: SafetyDataSheetAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SafetyDataSheetAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SafetyDataSheetAPI
provider_slug: safetydatasheetapi
slug: safetydatasheetapi-domain-security
source_filename: safetydatasheetapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: safetydatasheetapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:51:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.safetydatasheetapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:15:10 2027 GMT\n  hsts: null\ndomains:\n- domain: safetydatasheetapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/safetydatasheetapi/security/safetydatasheetapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Safety Data Sheets
- msds
- Ghs Classification
- Chemical Compliance
- EHS
- Regulatory Compliance
- Document Extraction
- OCR
- Pdf to Json
- Data Normalization
- ERP Integration
- PLM
- Supply Chain
- Chemicals
---
