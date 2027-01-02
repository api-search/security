---
api_specs:
- filename: gameception-games-health-api-openapi.yml
  format: yaml
  label: Gameception.games Health API
  slug: gameception-games-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameception-games/openapi/gameception-games-health-api-openapi.yml
- filename: gameception-games-x402-api-openapi.yml
  format: yaml
  label: Gameception.games X402 API
  slug: gameception-games-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameception-games/openapi/gameception-games-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gameception.games
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 12:13:56 2027 GMT
  host: gameception.games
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
name: Gameception.games Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gameception.games, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Gameception.games
provider_slug: gameception-games
slug: gameception-games-domain-security
source_filename: gameception-games-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gameception.games\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:13:56 2027 GMT\n  hsts: false\ndomains:\n- domain: gameception.games\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gameception-games/security/gameception-games-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Games
- Blockchain
- Solana
- x402
- MCP
- A2A
- DeFi
- Agents
---
