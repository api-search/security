---
api_specs:
- filename: virtuosis-voice-biomarker-api-accounts-api-openapi.yml
  format: yaml
  label: Virtuosis Voice Biomarker API Accounts API
  slug: virtuosis-voice-biomarker-api-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtuosis-voice-biomarker-api/openapi/virtuosis-voice-biomarker-api-accounts-api-openapi.yml
- filename: virtuosis-voice-biomarker-api-recordings-api-openapi.yml
  format: yaml
  label: Virtuosis Voice Biomarker API Recordings API
  slug: virtuosis-voice-biomarker-api-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtuosis-voice-biomarker-api/openapi/virtuosis-voice-biomarker-api-recordings-api-openapi.yml
- filename: virtuosis-voice-biomarker-api-usage-api-openapi.yml
  format: yaml
  label: Virtuosis Voice Biomarker API Usage API
  slug: virtuosis-voice-biomarker-api-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtuosis-voice-biomarker-api/openapi/virtuosis-voice-biomarker-api-usage-api-openapi.yml
- filename: virtuosis-voice-biomarker-api-ping-api-openapi.yml
  format: yaml
  label: Virtuosis Voice Biomarker API Ping API
  slug: virtuosis-voice-biomarker-api-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtuosis-voice-biomarker-api/openapi/virtuosis-voice-biomarker-api-ping-api-openapi.yml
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
  domain: virtuosis.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
  - zoom
hosts:
- cert_expires: Jan 26 05:49:20 2027 GMT
  host: www.virtuosis.ai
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
- cert_expires: Feb 10 11:29:15 2027 GMT
  host: docs.virtuosis.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: api.virtuosis.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Virtuosis Voice Biomarker API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Virtuosis Voice Biomarker API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Virtuosis Voice Biomarker API
provider_slug: virtuosis-voice-biomarker-api
slug: virtuosis-voice-biomarker-api-domain-security
source_filename: virtuosis-voice-biomarker-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.virtuosis.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:49:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.virtuosis.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:29:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.virtuosis.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: virtuosis.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - notion\n  - zoom\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/virtuosis-voice-biomarker-api/security/virtuosis-voice-biomarker-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Health
- Voice Biomarkers
- Speech Analysis
- acoustic analysis
- Medical Devices
- Mental Health
- Wellbeing
- neurodegenerative screening
- Telehealth
- Remote Monitoring
- communication coaching
- Clinical Research
- Health AI
- Clinical Decision Support
---
