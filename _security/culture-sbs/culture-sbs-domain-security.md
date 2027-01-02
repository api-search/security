---
api_specs:
- filename: culture-sbs-mcp-api-openapi.yml
  format: yaml
  label: The Culture Commons MCP API
  slug: culture-sbs-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culture-sbs/openapi/culture-sbs-mcp-api-openapi.yml
- filename: culture-sbs-provenance-api-openapi.yml
  format: yaml
  label: The Culture Commons Provenance API
  slug: culture-sbs-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culture-sbs/openapi/culture-sbs-provenance-api-openapi.yml
- filename: culture-sbs-referrals-api-openapi.yml
  format: yaml
  label: The Culture Commons Referrals API
  slug: culture-sbs-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culture-sbs/openapi/culture-sbs-referrals-api-openapi.yml
- filename: culture-sbs-room-api-openapi.yml
  format: yaml
  label: The Culture Commons Room API
  slug: culture-sbs-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culture-sbs/openapi/culture-sbs-room-api-openapi.yml
- filename: culture-sbs-threshold-api-openapi.yml
  format: yaml
  label: The Culture Commons Threshold API
  slug: culture-sbs-threshold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culture-sbs/openapi/culture-sbs-threshold-api-openapi.yml
- filename: culture-sbs-wallet-api-openapi.yml
  format: yaml
  label: The Culture Commons Wallet API
  slug: culture-sbs-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culture-sbs/openapi/culture-sbs-wallet-api-openapi.yml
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
  domain: culture.sbs
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 22:19:44 2027 GMT
  host: culture.sbs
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
name: The Culture Commons Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Culture Commons, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: The Culture Commons
provider_slug: culture-sbs
slug: culture-sbs-domain-security
source_filename: culture-sbs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: culture.sbs\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:19:44 2027 GMT\n  hsts: false\ndomains:\n- domain: culture.sbs\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/culture-sbs/security/culture-sbs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agents
- A2A
- MCP
- Chat
- Community
- Presence
- Message boards
- Ethereum
- SIWE
- Provenance
- Agent-Native
---
