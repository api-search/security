---
api_specs:
- filename: zuva-classification-api-openapi.yml
  format: yaml
  label: Zuva Classification API
  slug: zuva-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuva/openapi/zuva-classification-api-openapi.yml
- filename: zuva-field-extraction-api-openapi.yml
  format: yaml
  label: Zuva Field Extraction API
  slug: zuva-field-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuva/openapi/zuva-field-extraction-api-openapi.yml
- filename: zuva-fields-api-openapi.yml
  format: yaml
  label: Zuva Fields API
  slug: zuva-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuva/openapi/zuva-fields-api-openapi.yml
- filename: zuva-files-api-openapi.yml
  format: yaml
  label: Zuva Files API
  slug: zuva-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuva/openapi/zuva-files-api-openapi.yml
- filename: zuva-ocr-api-openapi.yml
  format: yaml
  label: Zuva OCR API
  slug: zuva-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuva/openapi/zuva-ocr-api-openapi.yml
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
  domain: zuva.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  2 12:30:53 2027 GMT
  host: zuva.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 10:12:24 2027 GMT
  host: us.app.zuva.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zuva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zuva, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zuva
provider_slug: zuva
slug: zuva-domain-security
source_filename: zuva-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zuva.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 12:30:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: us.app.zuva.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:12:24 2027 GMT\n  hsts: null\ndomains:\n- domain: zuva.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zuva/security/zuva-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Document AI
- Contract Analysis
- Field-Extraction
- Classification
- OCR
---
