---
api_specs:
- filename: recta-build-golden-corridor-api-openapi.yml
  format: yaml
  label: Recta Golden Corridor API
  slug: recta-build-golden-corridor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recta-build/openapi/recta-build-golden-corridor-api-openapi.yml
- filename: recta-build-preflight-api-openapi.yml
  format: yaml
  label: Recta Preflight API
  slug: recta-build-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recta-build/openapi/recta-build-preflight-api-openapi.yml
- filename: recta-build-status-api-openapi.yml
  format: yaml
  label: Recta Status API
  slug: recta-build-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recta-build/openapi/recta-build-status-api-openapi.yml
- filename: recta-build-x402-api-openapi.yml
  format: yaml
  label: Recta X402 API
  slug: recta-build-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recta-build/openapi/recta-build-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: recta.build
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 08:30:23 2027 GMT
  host: recta.build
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
name: Recta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recta, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Recta
provider_slug: recta-build
slug: recta-build-domain-security
source_filename: recta-build-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recta.build\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 08:30:23 2027 GMT\n  hsts: false\ndomains:\n- domain: recta.build\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recta-build/security/recta-build-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Blockchain
- Cross-Chain
- Stablecoins
- Bridge
- AI Agents
- MCP
- x402
- Payments
---
