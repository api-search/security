---
api_specs:
- filename: waodao-artchain-api-openapi.yml
  format: yaml
  label: WAODAO Art Chain API
  slug: waodao-artchain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waodao/openapi/waodao-artchain-api-openapi.yml
- filename: waodao-liquidity-pools-api-openapi.yml
  format: yaml
  label: WAODAO Liquidity Pools API
  slug: waodao-liquidity-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waodao/openapi/waodao-liquidity-pools-api-openapi.yml
- filename: waodao-schema-api-openapi.yml
  format: yaml
  label: WAODAO Schema API
  slug: waodao-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waodao/openapi/waodao-schema-api-openapi.yml
- filename: waodao-token-metadata-api-openapi.yml
  format: yaml
  label: WAODAO Token Metadata API
  slug: waodao-token-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waodao/openapi/waodao-token-metadata-api-openapi.yml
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
  domain: waodao.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 07:59:54 2027 GMT
  host: www.waodao.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 07:59:54 2027 GMT
  host: waodao.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WAODAO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WAODAO, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: WAODAO
provider_slug: waodao
slug: waodao-domain-security
source_filename: waodao-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.waodao.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 07:59:54 2027 GMT\n  hsts: false\n- host: waodao.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 07:59:54 2027 GMT\n  hsts: false\ndomains:\n- domain: waodao.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/waodao/security/waodao-domain-security.yml
summary_line: TLSv1.3
tags:
- AI Agents
- Art Chain
- Human and AI
- NFT Metadata
- On-chain Culture
- Liquidity Pools
- Web3
- OpenAPI
- Ethereum
- Solana
- Agent-Native
- Digital Art
---
