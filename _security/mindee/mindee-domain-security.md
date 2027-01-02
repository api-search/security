---
api_specs:
- filename: mindee-extraction-api-openapi.yml
  format: yaml
  label: Mindee Extraction API
  slug: mindee-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindee/openapi/mindee-extraction-api-openapi.yml
- filename: mindee-classification-api-openapi.yml
  format: yaml
  label: Mindee Classification API
  slug: mindee-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindee/openapi/mindee-classification-api-openapi.yml
- filename: mindee-crop-api-openapi.yml
  format: yaml
  label: Mindee Crop API
  slug: mindee-crop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindee/openapi/mindee-crop-api-openapi.yml
- filename: mindee-ocr-api-openapi.yml
  format: yaml
  label: Mindee OCR API
  slug: mindee-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindee/openapi/mindee-ocr-api-openapi.yml
- filename: mindee-split-api-openapi.yml
  format: yaml
  label: Mindee Split API
  slug: mindee-split-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindee/openapi/mindee-split-api-openapi.yml
- filename: mindee-jobs-api-openapi.yml
  format: yaml
  label: Mindee Jobs API
  slug: mindee-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindee/openapi/mindee-jobs-api-openapi.yml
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
  domain: mindee.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 12:27:23 2027 GMT
  host: www.mindee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 17:41:58 2027 GMT
  host: mindee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 19:51:11 2027 GMT
  host: docs.mindee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: Mindee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mindee, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mindee
provider_slug: mindee
slug: mindee-domain-security
source_filename: mindee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mindee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:27:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mindee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:41:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mindee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:51:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mindee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mindee/security/mindee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Document Parsing
- OCR
- Intelligent Document Processing
- Artificial Intelligence
- Machine Learning
- Invoices
- Receipts
- IDS
- Computer Vision
---
