---
api_specs:
- filename: anchorpad-fun-agent-api-openapi.yml
  format: yaml
  label: AnchorPad Agent API
  slug: anchorpad-fun-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anchorpad-fun/openapi/anchorpad-fun-agent-api-openapi.yml
- filename: anchorpad-fun-agents-api-openapi.yml
  format: yaml
  label: AnchorPad Agents API
  slug: anchorpad-fun-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anchorpad-fun/openapi/anchorpad-fun-agents-api-openapi.yml
- filename: anchorpad-fun-launches-api-openapi.yml
  format: yaml
  label: AnchorPad Launches API
  slug: anchorpad-fun-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anchorpad-fun/openapi/anchorpad-fun-launches-api-openapi.yml
- filename: anchorpad-fun-mcp-api-openapi.yml
  format: yaml
  label: AnchorPad MCP API
  slug: anchorpad-fun-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anchorpad-fun/openapi/anchorpad-fun-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: anchorpad.fun
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 18:30:55 2027 GMT
  host: anchorpad.fun
  hsts: false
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
name: AnchorPad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AnchorPad, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AnchorPad
provider_slug: anchorpad-fun
slug: anchorpad-fun-domain-security
source_filename: anchorpad-fun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anchorpad.fun\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:30:55 2027 GMT\n  hsts: false\ndomains:\n- domain: anchorpad.fun\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anchorpad-fun/security/anchorpad-fun-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Solana
- Artificial Intelligence
- Cryptocurrency
- Launchpad
---
