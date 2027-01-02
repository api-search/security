---
api_specs:
- filename: pho-chat-agents-api-openapi.yml
  format: yaml
  label: Phở Chat Agents API
  slug: pho-chat-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pho-chat/openapi/pho-chat-agents-api-openapi.yml
- filename: pho-chat-artifacts-api-openapi.yml
  format: yaml
  label: Phở Chat Artifacts API
  slug: pho-chat-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pho-chat/openapi/pho-chat-artifacts-api-openapi.yml
- filename: pho-chat-runs-api-openapi.yml
  format: yaml
  label: Phở Chat Runs API
  slug: pho-chat-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pho-chat/openapi/pho-chat-runs-api-openapi.yml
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
  domain: pho.chat
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 06:22:32 2027 GMT
  host: pho.chat
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 17:37:59 2027 GMT
  host: docs.pho.chat
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 21:32:54 2027 GMT
  host: api.pho.chat
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Phở Chat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phở Chat, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Phở Chat
provider_slug: pho-chat
slug: pho-chat-domain-security
source_filename: pho-chat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pho.chat\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:22:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.pho.chat\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 17:37:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pho.chat\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:32:54 2027 GMT\n  hsts: null\ndomains:\n- domain: pho.chat\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pho-chat/security/pho-chat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Healthcare
- Research
- Citations
- Clinical
---
