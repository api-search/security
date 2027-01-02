---
api_specs:
- filename: agenticbooks-ai-openapi-generated.yml
  format: yaml
  label: AgenticBooks API
  slug: agenticbooks-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticbooks-ai/openapi/_ae-authored/agenticbooks-ai-openapi-generated.yml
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
  domain: agenticbooks.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 12:02:57 2027 GMT
  host: agenticbooks.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 22:40:26 2027 GMT
  host: www.agenticbooks.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 16:39:39 2027 GMT
  host: api.agenticbooks.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AgenticBooks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgenticBooks, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: AgenticBooks
provider_slug: agenticbooks-ai
slug: agenticbooks-ai-domain-security
source_filename: agenticbooks-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agenticbooks.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:02:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.agenticbooks.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 22:40:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.agenticbooks.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:39:39 2027 GMT\n  hsts: null\ndomains:\n- domain: agenticbooks.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agenticbooks-ai/security/agenticbooks-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Bookkeeping
- Finance
- Automation
- Software-as-a-Service
---
