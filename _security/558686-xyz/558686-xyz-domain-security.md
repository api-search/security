---
api_specs:
- filename: 558686-xyz-base-usdc-api-openapi.yml
  format: yaml
  label: gpt55-token-gateway Base Usdc API
  slug: 558686-xyz-base-usdc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/558686-xyz/openapi/558686-xyz-base-usdc-api-openapi.yml
- filename: 558686-xyz-gpt55-model-gateway-api-openapi.yml
  format: yaml
  label: gpt55-token-gateway Gpt55 Model Gateway API
  slug: 558686-xyz-gpt55-model-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/558686-xyz/openapi/558686-xyz-gpt55-model-gateway-api-openapi.yml
- filename: 558686-xyz-gpt55-retained-high-intent-api-openapi.yml
  format: yaml
  label: gpt55-token-gateway Gpt55 Retained High Intent API
  slug: 558686-xyz-gpt55-retained-high-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/558686-xyz/openapi/558686-xyz-gpt55-retained-high-intent-api-openapi.yml
- filename: 558686-xyz-gpt55-retained-nonmodel-api-openapi.yml
  format: yaml
  label: gpt55-token-gateway Gpt55 Retained Nonmodel API
  slug: 558686-xyz-gpt55-retained-nonmodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/558686-xyz/openapi/558686-xyz-gpt55-retained-nonmodel-api-openapi.yml
- filename: 558686-xyz-wallet-security-api-openapi.yml
  format: yaml
  label: gpt55-token-gateway Wallet Security API
  slug: 558686-xyz-wallet-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/558686-xyz/openapi/558686-xyz-wallet-security-api-openapi.yml
- filename: 558686-xyz-wallet-signing-safety-pack-api-openapi.yml
  format: yaml
  label: gpt55-token-gateway Wallet Signing Safety Pack API
  slug: 558686-xyz-wallet-signing-safety-pack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/558686-xyz/openapi/558686-xyz-wallet-signing-safety-pack-api-openapi.yml
- filename: 558686-xyz-x402-api-openapi.yml
  format: yaml
  label: gpt55-token-gateway X402 API
  slug: 558686-xyz-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/558686-xyz/openapi/558686-xyz-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 558686.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 13:53:03 2027 GMT
  host: 558686.xyz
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
- cert_expires: Feb 27 13:53:03 2027 GMT
  host: gpt55.558686.xyz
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
name: gpt55-token-gateway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for gpt55-token-gateway, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: gpt55-token-gateway
provider_slug: 558686-xyz
slug: 558686-xyz-domain-security
source_filename: 558686-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 558686.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:53:03 2027 GMT\n  hsts: false\n- host: gpt55.558686.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:53:03 2027 GMT\n  hsts: null\ndomains:\n- domain: 558686.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/558686-xyz/security/558686-xyz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- x402
- Agentic Payments
- MCP
- A2A
- AI Gateway
- OpenAI-Compatible
- LLM
- AI Agents
- USDC
- Base
- API Relay
- Developer Tools
---
