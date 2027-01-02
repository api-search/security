---
api_specs:
- filename: sunbird-ai-api-openapi.json
  format: json
  label: Sunbird AI API API
  slug: sunbird-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunbird-ai/openapi/_original/sunbird-ai-api-openapi.json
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
  domain: sunbird.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 08:16:09 2027 GMT
  host: sunbird.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 06:09:25 2027 GMT
  host: docs.sunbird.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 20:48:51 2027 GMT
  host: api.sunbird.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sunbird AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sunbird AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sunbird AI
provider_slug: sunbird-ai
slug: sunbird-ai-domain-security
source_filename: sunbird-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sunbird.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 08:16:09 2027 GMT\n  hsts: false\n- host: docs.sunbird.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 06:09:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sunbird.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:48:51 2027 GMT\n  hsts: null\ndomains:\n- domain: sunbird.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sunbird-ai/security/sunbird-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Non-Profit
- Social Impact
- Uganda
- Machine Learning
---
