---
api_specs:
- filename: onchainagentintel-io-paid-x402-api-openapi.yml
  format: yaml
  label: Agent Zero Paid X402 API
  slug: onchainagentintel-io-paid-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onchainagentintel-io/openapi/onchainagentintel-io-paid-x402-api-openapi.yml
- filename: onchainagentintel-io-public-api-openapi.yml
  format: yaml
  label: Agent Zero Public API
  slug: onchainagentintel-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onchainagentintel-io/openapi/onchainagentintel-io-public-api-openapi.yml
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
  domain: onchainagentintel.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 00:27:41 2027 GMT
  host: onchainagentintel.io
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
- cert_expires: Feb 22 14:13:55 2027 GMT
  host: api.onchainagentintel.io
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
name: Agent Zero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Zero, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Agent Zero
provider_slug: onchainagentintel-io
slug: onchainagentintel-io-domain-security
source_filename: onchainagentintel-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onchainagentintel.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:27:41 2027 GMT\n  hsts: false\n- host: api.onchainagentintel.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 14:13:55 2027 GMT\n  hsts: null\ndomains:\n- domain: onchainagentintel.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onchainagentintel-io/security/onchainagentintel-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agents
- Agent Intelligence
- ERC-8004
- x402
- Agentic Commerce
- Blockchain
- Ethereum
- Base
- Web3
- MCP
- A2A
- Smart Contracts
- Security Audits
- Agent-Native
---
