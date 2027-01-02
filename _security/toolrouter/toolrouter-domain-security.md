---
api_specs:
- filename: toolrouter-api-reference-openapi.json
  format: json
  label: Toolrouter API Api-reference API
  slug: toolrouter-api-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrouter/openapi/_original/toolrouter-api-reference-openapi.json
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
  domain: toolrouter.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 10:08:53 2027 GMT
  host: toolrouter.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 19:21:11 2027 GMT
  host: docs.toolrouter.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.toolrouter.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ToolRouter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToolRouter, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: ToolRouter
provider_slug: toolrouter
slug: toolrouter-domain-security
source_filename: toolrouter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toolrouter.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 10:08:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.toolrouter.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 19:21:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.toolrouter.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: toolrouter.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toolrouter/security/toolrouter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Workflows
- Startups
- Automation
- Founders
---
