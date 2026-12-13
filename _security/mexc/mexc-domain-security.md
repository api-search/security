---
api_specs:
- filename: mexc-accounts-and-transactions-api-openapi.yml
  format: yaml
  label: MEXC Accounts and Transactions API
  slug: mexc-accounts-and-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mexc/openapi/mexc-accounts-and-transactions-api-openapi.yml
- filename: mexc-eft-api-openapi.yml
  format: yaml
  label: MEXC EFT API
  slug: mexc-eft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mexc/openapi/mexc-eft-api-openapi.yml
- filename: mexc-margin-api-openapi.yml
  format: yaml
  label: MEXC Margin API
  slug: mexc-margin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mexc/openapi/mexc-margin-api-openapi.yml
- filename: mexc-market-date-endpoints-api-openapi.yml
  format: yaml
  label: MEXC Market Date Endpoints API
  slug: mexc-market-date-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mexc/openapi/mexc-market-date-endpoints-api-openapi.yml
- filename: mexc-parent-child-account-api-openapi.yml
  format: yaml
  label: MEXC Parent child account API
  slug: mexc-parent-child-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mexc/openapi/mexc-parent-child-account-api-openapi.yml
- filename: mexc-quote-api-openapi.yml
  format: yaml
  label: MEXC Quote API
  slug: mexc-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mexc/openapi/mexc-quote-api-openapi.yml
- filename: mexc-rebate-api-openapi.yml
  format: yaml
  label: MEXC Rebate API
  slug: mexc-rebate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mexc/openapi/mexc-rebate-api-openapi.yml
- filename: mexc-spot-account-trade-api-openapi.yml
  format: yaml
  label: MEXC Spot Account/Trade API
  slug: mexc-spot-account-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mexc/openapi/mexc-spot-account-trade-api-openapi.yml
- filename: mexc-wallet-api-openapi.yml
  format: yaml
  label: MEXC Wallet API
  slug: mexc-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mexc/openapi/mexc-wallet-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: mexc.com
  spf: true
hosts:
- cert_expires: Feb 15 01:57:15 2027 GMT
  host: www.mexc.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: wbs-api.mexc.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 15 01:57:15 2027 GMT
  host: contract.mexc.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MEXC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MEXC, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MEXC
provider_slug: mexc
slug: mexc-domain-security
source_filename: mexc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mexc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 01:57:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: wbs-api.mexc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: contract.mexc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 01:57:15 2027 GMT\n  hsts: null\ndomains:\n- domain: mexc.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mexc/security/mexc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Exchange
- Trading
- Futures
- Market Data
- Finance
- Blockchain
---
