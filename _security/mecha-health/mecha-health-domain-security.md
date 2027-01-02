---
api_specs:
- filename: mecha-health-models-api-openapi.yml
  format: yaml
  label: Mecha Health Models API
  slug: mecha-health-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mecha-health/openapi/mecha-health-models-api-openapi.yml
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
  domain: mecha-health.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 14:36:09 2027 GMT
  host: www.mecha-health.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 19:40:13 2027 GMT
  host: docs.mecha-health.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.mecha-health.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mecha Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mecha Health, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mecha Health
provider_slug: mecha-health
slug: mecha-health-domain-security
source_filename: mecha-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mecha-health.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:36:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.mecha-health.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 19:40:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mecha-health.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mecha-health.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mecha-health/security/mecha-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Medical Imaging
- Radiology
- Artificial Intelligence
- Foundation Models
- Machine Learning
---
