---
api_specs:
- filename: graphadvocate-com-agent-api-openapi.yml
  format: yaml
  label: PaulieB14 Agent API
  slug: graphadvocate-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-agent-api-openapi.yml
- filename: graphadvocate-com-ask-api-openapi.yml
  format: yaml
  label: PaulieB14 Ask API
  slug: graphadvocate-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-ask-api-openapi.yml
- filename: graphadvocate-com-hyperliquid-api-openapi.yml
  format: yaml
  label: PaulieB14 Hyperliquid API
  slug: graphadvocate-com-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-hyperliquid-api-openapi.yml
- filename: graphadvocate-com-kalshi-api-openapi.yml
  format: yaml
  label: PaulieB14 Kalshi API
  slug: graphadvocate-com-kalshi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-kalshi-api-openapi.yml
- filename: graphadvocate-com-kalshi-polymarket-api-openapi.yml
  format: yaml
  label: PaulieB14 Kalshi Polymarket API
  slug: graphadvocate-com-kalshi-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-kalshi-polymarket-api-openapi.yml
- filename: graphadvocate-com-narrative-api-openapi.yml
  format: yaml
  label: PaulieB14 Narrative API
  slug: graphadvocate-com-narrative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-narrative-api-openapi.yml
- filename: graphadvocate-com-onchain-x402-api-openapi.yml
  format: yaml
  label: PaulieB14 Onchain X402 API
  slug: graphadvocate-com-onchain-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-onchain-x402-api-openapi.yml
- filename: graphadvocate-com-polymarket-api-openapi.yml
  format: yaml
  label: PaulieB14 Polymarket API
  slug: graphadvocate-com-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-polymarket-api-openapi.yml
- filename: graphadvocate-com-predmarket-api-openapi.yml
  format: yaml
  label: PaulieB14 Predmarket API
  slug: graphadvocate-com-predmarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-predmarket-api-openapi.yml
- filename: graphadvocate-com-route-api-openapi.yml
  format: yaml
  label: PaulieB14 Route API
  slug: graphadvocate-com-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-route-api-openapi.yml
- filename: graphadvocate-com-uniswap-api-openapi.yml
  format: yaml
  label: PaulieB14 Uniswap API
  slug: graphadvocate-com-uniswap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphadvocate-com/openapi/graphadvocate-com-uniswap-api-openapi.yml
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
  domain: graphadvocate.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 22:10:53 2027 GMT
  host: graphadvocate.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 23:29:46 2027 GMT
  host: docs.graphadvocate.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PaulieB14 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PaulieB14, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PaulieB14
provider_slug: graphadvocate-com
slug: graphadvocate-com-domain-security
source_filename: graphadvocate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: graphadvocate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:10:53 2027 GMT\n  hsts: null\n- host: docs.graphadvocate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 23:29:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: graphadvocate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/graphadvocate-com/security/graphadvocate-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Blockchain
- On-Chain Data
- The Graph
- Subgraph
- GraphQL
- MCP
- A2A
- x402
- Agentic Commerce
- AI Agents
- DeFi
- Prediction Markets
- Trader Intelligence
- Web3
---
