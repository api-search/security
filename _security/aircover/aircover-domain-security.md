---
api_specs:
- filename: aircover-discovery-api-openapi.yml
  format: yaml
  label: Aircover Discovery API
  slug: aircover-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircover/openapi/aircover-discovery-api-openapi.yml
- filename: aircover-mcp-api-openapi.yml
  format: yaml
  label: Aircover MCP API
  slug: aircover-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircover/openapi/aircover-mcp-api-openapi.yml
- filename: aircover-oauth-api-openapi.yml
  format: yaml
  label: Aircover OAuth API
  slug: aircover-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircover/openapi/aircover-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aircover.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb  8 03:29:36 2027 GMT
  host: www.aircover.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 07:05:51 2027 GMT
  host: api.aircover.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Aircover Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aircover, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Aircover
provider_slug: aircover
slug: aircover-domain-security
source_filename: aircover-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aircover.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 03:29:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.aircover.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:05:51 2027 GMT\n  hsts: null\ndomains:\n- domain: aircover.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aircover/security/aircover-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sales Enablement
- Conversation Intelligence
- Sales Coaching
- Revenue Intelligence
- AI Agents
- MCP
- Agent-Native
- CRM
- Meetings
- Transcription
- OAuth
- Authentication
---
