---
api_specs:
- filename: taifoon-io-bridge-api-openapi.yml
  format: yaml
  label: Taifoon Bridge API
  slug: taifoon-io-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-bridge-api-openapi.yml
- filename: taifoon-io-chain-api-openapi.yml
  format: yaml
  label: Taifoon Chain API
  slug: taifoon-io-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-chain-api-openapi.yml
- filename: taifoon-io-commerce-api-openapi.yml
  format: yaml
  label: Taifoon Commerce API
  slug: taifoon-io-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-commerce-api-openapi.yml
- filename: taifoon-io-exchange-api-openapi.yml
  format: yaml
  label: Taifoon Exchange API
  slug: taifoon-io-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-exchange-api-openapi.yml
- filename: taifoon-io-intel-api-openapi.yml
  format: yaml
  label: Taifoon Intel API
  slug: taifoon-io-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-intel-api-openapi.yml
- filename: taifoon-io-jev-api-openapi.yml
  format: yaml
  label: Taifoon Jev API
  slug: taifoon-io-jev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-jev-api-openapi.yml
- filename: taifoon-io-network-api-openapi.yml
  format: yaml
  label: Taifoon Network API
  slug: taifoon-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-network-api-openapi.yml
- filename: taifoon-io-pipe-api-openapi.yml
  format: yaml
  label: Taifoon Pipe API
  slug: taifoon-io-pipe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-pipe-api-openapi.yml
- filename: taifoon-io-proofs-api-openapi.yml
  format: yaml
  label: Taifoon Proofs API
  slug: taifoon-io-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-proofs-api-openapi.yml
- filename: taifoon-io-root-api-openapi.yml
  format: yaml
  label: Taifoon Root API
  slug: taifoon-io-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-root-api-openapi.yml
- filename: taifoon-io-routes-api-openapi.yml
  format: yaml
  label: Taifoon Routes API
  slug: taifoon-io-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-routes-api-openapi.yml
- filename: taifoon-io-streams-api-openapi.yml
  format: yaml
  label: Taifoon Streams API
  slug: taifoon-io-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-streams-api-openapi.yml
- filename: taifoon-io-x402-api-openapi.yml
  format: yaml
  label: Taifoon X402 API
  slug: taifoon-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-x402-api-openapi.yml
- filename: taifoon-io-agents-api-openapi.yml
  format: yaml
  label: Taifoon Agents API
  slug: taifoon-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-agents-api-openapi.yml
- filename: taifoon-io-proof-api-openapi.yml
  format: yaml
  label: Taifoon Proof API
  slug: taifoon-io-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-proof-api-openapi.yml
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
  domain: taifoon.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 08:51:32 2027 GMT
  host: www.taifoon.io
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
- cert_expires: Feb 14 11:16:00 2027 GMT
  host: coord.taifoon.io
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
- cert_expires: Feb 14 11:16:00 2027 GMT
  host: taifoon.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Taifoon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taifoon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Taifoon
provider_slug: taifoon-io
slug: taifoon-io-domain-security
source_filename: taifoon-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.taifoon.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 08:51:32 2027 GMT\n  hsts: false\n- host: coord.taifoon.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:16:00 2027 GMT\n  hsts: false\n- host: taifoon.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:16:00 2027 GMT\n  hsts: false\ndomains:\n- domain: taifoon.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taifoon-io/security/taifoon-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Agents
- Agent Coordination
- Blockchain
- Escrow
- MCP
- A2A
- Web3
---
