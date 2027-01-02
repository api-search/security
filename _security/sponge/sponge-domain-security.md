---
api_specs:
- filename: sponge-agents-api-openapi.yml
  format: yaml
  label: Sponge Agents API
  slug: sponge-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponge/openapi/sponge-agents-api-openapi.yml
- filename: sponge-cards-api-openapi.yml
  format: yaml
  label: Sponge Cards API
  slug: sponge-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponge/openapi/sponge-cards-api-openapi.yml
- filename: sponge-fiat-api-openapi.yml
  format: yaml
  label: Sponge Fiat API
  slug: sponge-fiat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponge/openapi/sponge-fiat-api-openapi.yml
- filename: sponge-mpp-api-openapi.yml
  format: yaml
  label: Sponge MPP API
  slug: sponge-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponge/openapi/sponge-mpp-api-openapi.yml
- filename: sponge-payments-api-openapi.yml
  format: yaml
  label: Sponge Payments API
  slug: sponge-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponge/openapi/sponge-payments-api-openapi.yml
- filename: sponge-secrets-api-openapi.yml
  format: yaml
  label: Sponge Secrets API
  slug: sponge-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponge/openapi/sponge-secrets-api-openapi.yml
- filename: sponge-sponge-card-api-openapi.yml
  format: yaml
  label: Sponge Card API
  slug: sponge-sponge-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponge/openapi/sponge-sponge-card-api-openapi.yml
- filename: sponge-trading-api-openapi.yml
  format: yaml
  label: Sponge Trading API
  slug: sponge-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponge/openapi/sponge-trading-api-openapi.yml
- filename: sponge-transfers-api-openapi.yml
  format: yaml
  label: Sponge Transfers API
  slug: sponge-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponge/openapi/sponge-transfers-api-openapi.yml
- filename: sponge-wallet-api-openapi.yml
  format: yaml
  label: Sponge Wallet API
  slug: sponge-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponge/openapi/sponge-wallet-api-openapi.yml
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
  domain: paysponge.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 03:19:06 2027 GMT
  host: paysponge.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  2 03:19:06 2027 GMT
  host: docs.paysponge.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  3 08:22:59 2027 GMT
  host: api.wallet.paysponge.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sponge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sponge, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sponge
provider_slug: sponge
slug: sponge-domain-security
source_filename: sponge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paysponge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 03:19:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.paysponge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 03:19:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.wallet.paysponge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:22:59 2027 GMT\n  hsts: null\ndomains:\n- domain: paysponge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sponge/security/sponge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agentic Payments
- AI Agents
- Wallets
- Cryptocurrency
- Payments
- Stablecoins
- x402
- MPP
- Financial Infrastructure
- MCP
- Fintech
- Cards
- On-Ramp
---
