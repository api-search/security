---
api_specs:
- filename: thx93-dev-evidence-api-openapi.yml
  format: yaml
  label: THX93 Evidence API
  slug: thx93-dev-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thx93-dev/openapi/thx93-dev-evidence-api-openapi.yml
- filename: thx93-dev-mcp-api-openapi.yml
  format: yaml
  label: THX93 MCP API
  slug: thx93-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thx93-dev/openapi/thx93-dev-mcp-api-openapi.yml
- filename: thx93-dev-weather-api-openapi.yml
  format: yaml
  label: THX93 Weather API
  slug: thx93-dev-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thx93-dev/openapi/thx93-dev-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: thx93.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 19:52:49 2027 GMT
  host: thx93.dev
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: THX93 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for THX93, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: THX93
provider_slug: thx93-dev
slug: thx93-dev-domain-security
source_filename: thx93-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thx93.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:52:49 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: thx93.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thx93-dev/security/thx93-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Agents
- Claim Verification
- Fact Checking
- MCP
- x402
- Micropayments
- Weather
- Web Evidence
---
