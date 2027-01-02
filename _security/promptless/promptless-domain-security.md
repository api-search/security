---
api_specs:
- filename: promptless-agent-sign-up-api-openapi.yml
  format: yaml
  label: Promptless Agent sign-up API
  slug: promptless-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-agent-sign-up-api-openapi.yml
- filename: promptless-read-endpoints-api-openapi.yml
  format: yaml
  label: Promptless Read endpoints API
  slug: promptless-read-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-read-endpoints-api-openapi.yml
- filename: promptless-term-base-api-openapi.yml
  format: yaml
  label: Promptless Term base API
  slug: promptless-term-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-term-base-api-openapi.yml
- filename: promptless-triggers-api-openapi.yml
  format: yaml
  label: Promptless Triggers API
  slug: promptless-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptless/openapi/promptless-triggers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: promptless.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 03:04:36 2027 GMT
  host: promptless.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Promptless Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Promptless, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Promptless
provider_slug: promptless
slug: promptless-domain-security
source_filename: promptless-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: promptless.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:04:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: promptless.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/promptless/security/promptless-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Documentation
- AI Agents
- Developer Tools
- MCP
- Technical Writing
- Automation
---
