---
api_specs:
- filename: harmonic-ai-companies-api-openapi.yml
  format: yaml
  label: Harmonic REST & GraphQL API
  slug: harmonic-rest-graphql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harmonic-ai/openapi/harmonic-ai-companies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: harmonic.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Jan 29 15:59:22 2027 GMT
  host: www.harmonic.ai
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
- cert_expires: Mar 13 09:06:53 2027 GMT
  host: console.harmonic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 18:26:11 2027 GMT
  host: api.harmonic.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Harmonic.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Harmonic.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Harmonic.ai
provider_slug: harmonic-ai
slug: harmonic-ai-domain-security
source_filename: harmonic-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.harmonic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 15:59:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: console.harmonic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 09:06:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.harmonic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 18:26:11 2027 GMT\n  hsts: null\ndomains:\n- domain: harmonic.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/harmonic-ai/security/harmonic-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Startup Intelligence
- Venture Capital
- Company Data
- People Data
- Investor Data
- Funding Data
- Data Enrichment
- Sales Intelligence
- Market Intelligence
- GraphQL
- MCP
- Agent-Native
---
