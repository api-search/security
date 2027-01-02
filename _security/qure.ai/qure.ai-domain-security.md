---
api_specs:
- filename: qure.ai-fetch-results-api-openapi.yml
  format: yaml
  label: Qure.ai Fetch Results API
  slug: qure.ai-fetch-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qure.ai/openapi/qure.ai-fetch-results-api-openapi.yml
- filename: qure.ai-initiate-computation-api-openapi.yml
  format: yaml
  label: Qure.ai Initiate Computation API
  slug: qure.ai-initiate-computation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qure.ai/openapi/qure.ai-initiate-computation-api-openapi.yml
- filename: qure.ai-upload-dicoms-api-openapi.yml
  format: yaml
  label: Qure.ai Upload DICOMs API
  slug: qure.ai-upload-dicoms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qure.ai/openapi/qure.ai-upload-dicoms-api-openapi.yml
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
  domain: qure.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 14 15:33:32 2027 GMT
  host: www.qure.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 13:33:42 2027 GMT
  host: docs.qure.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Qure.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qure.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Qure.ai
provider_slug: qure.ai
slug: qure.ai-domain-security
source_filename: qure.ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qure.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:33:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.qure.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:33:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: qure.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qure.ai/security/qure.ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Healthcare
- Medical Imaging
- Radiology
- Machine Learning
- DICOM
- Diagnostics
- Clinical Decision Support
- Health Tech
- Company
---
