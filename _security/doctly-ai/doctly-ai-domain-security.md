---
api_specs:
- filename: doctly-ai-documents-api-openapi.yml
  format: yaml
  label: Doctly Documents API
  slug: doctly-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doctly-ai/openapi/doctly-ai-documents-api-openapi.yml
- filename: doctly-ai-extractors-api-openapi.yml
  format: yaml
  label: Doctly Extractors API
  slug: doctly-ai-extractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doctly-ai/openapi/doctly-ai-extractors-api-openapi.yml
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
  domain: doctly.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: doctly.ai
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 04:53:50 2027 GMT
  host: docs.doctly.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.doctly.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Doctly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Doctly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Doctly
provider_slug: doctly-ai
slug: doctly-ai-domain-security
source_filename: doctly-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: doctly.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: docs.doctly.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 04:53:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.doctly.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: doctly.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doctly-ai/security/doctly-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Document Parsing
- PDF
- Markdown
- Data Extraction
- OCR
---
