---
api_specs:
- filename: evidently-dashboards-api-openapi.yml
  format: yaml
  label: Evidently AI Dashboards API
  slug: evidently-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidently/openapi/evidently-dashboards-api-openapi.yml
- filename: evidently-projects-api-openapi.yml
  format: yaml
  label: Evidently AI Projects API
  slug: evidently-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidently/openapi/evidently-projects-api-openapi.yml
- filename: evidently-service-api-openapi.yml
  format: yaml
  label: Evidently AI Service API
  slug: evidently-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidently/openapi/evidently-service-api-openapi.yml
- filename: evidently-snapshots-api-openapi.yml
  format: yaml
  label: Evidently AI Snapshots API
  slug: evidently-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidently/openapi/evidently-snapshots-api-openapi.yml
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
  domain: evidentlyai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: evidently.cloud
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 03:52:31 2027 GMT
  host: www.evidentlyai.com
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
- cert_expires: Jan 17 05:47:04 2027 GMT
  host: docs.evidentlyai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.evidently.cloud
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Evidently AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Evidently AI, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Evidently AI
provider_slug: evidently
slug: evidently-domain-security
source_filename: evidently-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.evidentlyai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:52:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.evidentlyai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 05:47:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.evidently.cloud\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: evidentlyai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: evidently.cloud\n  dnssec: false\n  caa:\
  \ []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evidently/security/evidently-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- ML Monitoring
- LLM Observability
- Data Drift
- Model Performance
- AI Evaluation
- Data Quality
- Open Source
- MLOps
- LLMOps
- Generative AI
---
