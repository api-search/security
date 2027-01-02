---
api_specs:
- filename: stele-ai-dev-openapi-generated.yml
  format: yaml
  label: Stele API
  slug: stele-ai-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stele-ai-dev/openapi/_ae-authored/stele-ai-dev-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: stele-ai.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 07:57:47 2027 GMT
  host: stele-ai.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 15:07:12 2027 GMT
  host: app.stele-ai.dev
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
name: Stele Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stele, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Stele
provider_slug: stele-ai-dev
slug: stele-ai-dev-domain-security
source_filename: stele-ai-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stele-ai.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 07:57:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.stele-ai.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:07:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: stele-ai.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stele-ai-dev/security/stele-ai-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Coding Agents
- Shared Memory
- Developer Tools
- MCP client
- CLI
---
