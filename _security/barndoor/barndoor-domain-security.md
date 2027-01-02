---
api_specs:
- filename: barndoor-agents-api-openapi.yml
  format: yaml
  label: Barndoor Agents API
  slug: barndoor-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barndoor/openapi/barndoor-agents-api-openapi.yml
- filename: barndoor-connections-api-openapi.yml
  format: yaml
  label: Barndoor Connections API
  slug: barndoor-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barndoor/openapi/barndoor-connections-api-openapi.yml
- filename: barndoor-mcp-proxy-api-openapi.yml
  format: yaml
  label: Barndoor MCP Proxy API
  slug: barndoor-mcp-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barndoor/openapi/barndoor-mcp-proxy-api-openapi.yml
- filename: barndoor-policies-api-openapi.yml
  format: yaml
  label: Barndoor Policies API
  slug: barndoor-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barndoor/openapi/barndoor-policies-api-openapi.yml
- filename: barndoor-policy-api-openapi.yml
  format: yaml
  label: Barndoor Policy API
  slug: barndoor-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barndoor/openapi/barndoor-policy-api-openapi.yml
- filename: barndoor-servers-api-openapi.yml
  format: yaml
  label: Barndoor Servers API
  slug: barndoor-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barndoor/openapi/barndoor-servers-api-openapi.yml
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
  domain: barndoor.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - stripe
  - zoom
hosts:
- cert_expires: Mar 14 03:13:26 2027 GMT
  host: barndoor.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 18:29:39 2027 GMT
  host: app.barndoor.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 18:29:39 2027 GMT
  host: docs.barndoor.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Barndoor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Barndoor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Barndoor
provider_slug: barndoor
slug: barndoor-domain-security
source_filename: barndoor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: barndoor.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 03:13:26 2027 GMT\n  hsts: false\n- host: app.barndoor.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:29:39 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.barndoor.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:29:39 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: barndoor.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n \
  \ - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/barndoor/security/barndoor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- AI Governance
- MCP
- Policy Enforcement
- OAuth
- Identity
- Security
- Audit
- Control Plane
- Authentication
---
