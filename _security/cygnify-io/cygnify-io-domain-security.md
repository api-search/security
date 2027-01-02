---
api_specs:
- filename: cygnify-io-ploy-ai-api-openapi.yml
  format: yaml
  label: Cygnify Ploy Ai API
  slug: cygnify-io-ploy-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cygnify-io/openapi/cygnify-io-ploy-ai-api-openapi.yml
- filename: cygnify-io-well-known-api-openapi.yml
  format: yaml
  label: Cygnify .well Known API
  slug: cygnify-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cygnify-io/openapi/cygnify-io-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cygnify.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 08:14:11 2027 GMT
  host: cygnify.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cygnify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cygnify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cygnify
provider_slug: cygnify-io
slug: cygnify-io-domain-security
source_filename: cygnify-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cygnify.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 08:14:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cygnify.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cygnify-io/security/cygnify-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Recruiting
- Recruitment Process Outsourcing
- Talent Acquisition
- Hiring
- Human Resources
- MCP
- AI Agents
---
