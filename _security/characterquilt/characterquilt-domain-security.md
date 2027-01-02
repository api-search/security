---
api_specs:
- filename: characterquilt-branding-api-openapi.yml
  format: yaml
  label: CharacterQuilt Branding API
  slug: characterquilt-branding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/characterquilt/openapi/characterquilt-branding-api-openapi.yml
- filename: characterquilt-discovery-api-openapi.yml
  format: yaml
  label: CharacterQuilt Discovery API
  slug: characterquilt-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/characterquilt/openapi/characterquilt-discovery-api-openapi.yml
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
  domain: characterquilt.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Jan 30 17:52:49 2027 GMT
  host: www.characterquilt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 18:46:18 2027 GMT
  host: mcp.characterquilt.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CharacterQuilt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CharacterQuilt, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CharacterQuilt
provider_slug: characterquilt
slug: characterquilt-domain-security
source_filename: characterquilt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.characterquilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:52:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.characterquilt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:46:18 2027 GMT\n  hsts: null\ndomains:\n- domain: characterquilt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/characterquilt/security/characterquilt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing
- Artificial Intelligence
- AI Agents
- Marketing Automation
- Campaign Management
- Brand Identity
- Computer Use Agents
- Y Combinator
- Data
- MCP
---
