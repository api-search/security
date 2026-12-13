---
api_specs:
- filename: one-inch-balance-api-openapi.yml
  format: yaml
  label: 1inch Balance API
  slug: one-inch-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-balance-api-openapi.yml
- filename: one-inch-orderbook-api-openapi.yml
  format: yaml
  label: 1inch Orderbook API
  slug: one-inch-orderbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-orderbook-api-openapi.yml
- filename: one-inch-portfolio-api-openapi.yml
  format: yaml
  label: 1inch Portfolio API
  slug: one-inch-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-portfolio-api-openapi.yml
- filename: one-inch-spotprice-api-openapi.yml
  format: yaml
  label: 1inch SpotPrice API
  slug: one-inch-spotprice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-spotprice-api-openapi.yml
- filename: one-inch-swap-api-openapi.yml
  format: yaml
  label: 1inch Swap API
  slug: one-inch-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-swap-api-openapi.yml
- filename: one-inch-token-api-openapi.yml
  format: yaml
  label: 1inch Token API
  slug: one-inch-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-token-api-openapi.yml
- filename: one-inch-gas-price-api-openapi.yml
  format: yaml
  label: 1inch Gas Price API
  slug: one-inch-gas-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-gas-price-api-openapi.yml
- filename: one-inch-approve-api-openapi.yml
  format: yaml
  label: 1inch Approve API
  slug: one-inch-approve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-approve-api-openapi.yml
- filename: one-inch-info-api-openapi.yml
  format: yaml
  label: 1inch Info API
  slug: one-inch-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-info-api-openapi.yml
- filename: one-inch-limit-order-v3-api-openapi.yml
  format: yaml
  label: 1inch Limit Order V3 API
  slug: one-inch-limit-order-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-limit-order-v3-api-openapi.yml
- filename: one-inch-tokens-api-openapi.yml
  format: yaml
  label: 1inch Tokens API
  slug: one-inch-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-tokens-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: 1inch.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: 1inch.dev
  spf: true
hosts:
- cert_expires: Feb 10 01:50:52 2027 GMT
  host: www.1inch.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 01:50:52 2027 GMT
  host: business.1inch.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 06:51:22 2027 GMT
  host: api.1inch.dev
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 1inch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 1inch, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: 1inch
provider_slug: one-inch
slug: one-inch-domain-security
source_filename: one-inch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.1inch.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 01:50:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: business.1inch.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 01:50:52 2027 GMT\n  hsts: false\n- host: api.1inch.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:51:22 2027 GMT\n  hsts: null\ndomains:\n- domain: 1inch.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: 1inch.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/one-inch/security/one-inch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web3
- DeFi
- Decentralized Exchange
- Aggregator
- Swap
- Multi-Chain
- Limit Orders
- Fusion
- Cross-Chain
---
