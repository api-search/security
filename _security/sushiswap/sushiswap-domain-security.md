---
api_specs:
- filename: sushiswap-deposit-api-openapi.yml
  format: yaml
  label: SushiSwap Deposit API
  slug: sushiswap-deposit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sushiswap/openapi/sushiswap-deposit-api-openapi.yml
- filename: sushiswap-liquidity-providers-api-openapi.yml
  format: yaml
  label: SushiSwap Liquidity Providers API
  slug: sushiswap-liquidity-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sushiswap/openapi/sushiswap-liquidity-providers-api-openapi.yml
- filename: sushiswap-pool-api-openapi.yml
  format: yaml
  label: SushiSwap Pool API
  slug: sushiswap-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sushiswap/openapi/sushiswap-pool-api-openapi.yml
- filename: sushiswap-price-api-openapi.yml
  format: yaml
  label: SushiSwap Price API
  slug: sushiswap-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sushiswap/openapi/sushiswap-price-api-openapi.yml
- filename: sushiswap-quote-api-openapi.yml
  format: yaml
  label: SushiSwap Quote API
  slug: sushiswap-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sushiswap/openapi/sushiswap-quote-api-openapi.yml
- filename: sushiswap-swap-api-openapi.yml
  format: yaml
  label: SushiSwap Swap API
  slug: sushiswap-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sushiswap/openapi/sushiswap-swap-api-openapi.yml
- filename: sushiswap-token-api-openapi.yml
  format: yaml
  label: SushiSwap Token API
  slug: sushiswap-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sushiswap/openapi/sushiswap-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sushi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 13:33:56 2027 GMT
  host: www.sushi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 14:37:47 2027 GMT
  host: sushi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 13:33:56 2027 GMT
  host: docs.sushi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SushiSwap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SushiSwap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SushiSwap
provider_slug: sushiswap
slug: sushiswap-domain-security
source_filename: sushiswap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sushi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 13:33:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sushi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:37:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sushi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 13:33:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sushi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sushiswap/security/sushiswap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DeFi
- Decentralized Exchange
- Cryptocurrency
- Web3
- Blockchain
- Multi-Chain
- Liquidity
- Swap
- Token Pricing
---
