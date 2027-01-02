---
api_specs:
- filename: vokse-ai-api-openapi.json
  format: json
  label: vokse API API
  slug: vokse-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vokse-ai/openapi/_original/vokse-ai-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: vokse.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 21:29:02 2027 GMT
  host: www.vokse.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 20:51:25 2027 GMT
  host: api.vokse.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vokse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vokse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Vokse
provider_slug: vokse-ai
slug: vokse-ai-domain-security
source_filename: vokse-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vokse.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 21:29:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vokse.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:51:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vokse.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vokse-ai/security/vokse-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Budgeting
- Personal Finance
- AI Assistant
- Open Banking
- Envelope Budgeting
- Household Finance
- Mobile App
- Developer API
---
