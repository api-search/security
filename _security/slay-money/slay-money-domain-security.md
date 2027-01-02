---
api_specs:
- filename: slay-money-account-api-openapi.yml
  format: yaml
  label: Slay Money Account API
  slug: slay-money-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-account-api-openapi.yml
- filename: slay-money-deposits-api-openapi.yml
  format: yaml
  label: Slay Money Deposits API
  slug: slay-money-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-deposits-api-openapi.yml
- filename: slay-money-identity-provider-api-openapi.yml
  format: yaml
  label: Slay Money Identity provider API
  slug: slay-money-identity-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-identity-provider-api-openapi.yml
- filename: slay-money-market-data-api-openapi.yml
  format: yaml
  label: Slay Money Market data API
  slug: slay-money-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-market-data-api-openapi.yml
- filename: slay-money-markets-api-openapi.yml
  format: yaml
  label: Slay Money Markets API
  slug: slay-money-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-markets-api-openapi.yml
- filename: slay-money-platform-api-openapi.yml
  format: yaml
  label: Slay Money Platform API
  slug: slay-money-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-platform-api-openapi.yml
- filename: slay-money-polymarket-api-openapi.yml
  format: yaml
  label: Slay Money Polymarket API
  slug: slay-money-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-polymarket-api-openapi.yml
- filename: slay-money-sign-in-api-openapi.yml
  format: yaml
  label: Slay Money Sign In API
  slug: slay-money-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-sign-in-api-openapi.yml
- filename: slay-money-social-api-openapi.yml
  format: yaml
  label: Slay Money Social API
  slug: slay-money-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-social-api-openapi.yml
- filename: slay-money-trading-api-openapi.yml
  format: yaml
  label: Slay Money Trading API
  slug: slay-money-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-trading-api-openapi.yml
- filename: slay-money-wallet-api-openapi.yml
  format: yaml
  label: Slay Money Wallet API
  slug: slay-money-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-wallet-api-openapi.yml
- filename: slay-money-withdrawals-api-openapi.yml
  format: yaml
  label: Slay Money Withdrawals API
  slug: slay-money-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-withdrawals-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: slay.money
  spf: true
hosts:
- cert_expires: Jan 25 01:36:34 2027 GMT
  host: www.slay.money
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Slay Money Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slay Money, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Slay Money
provider_slug: slay-money
slug: slay-money-domain-security
source_filename: slay-money-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.slay.money\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 01:36:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: slay.money\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slay-money/security/slay-money-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Prediction-Market
- Cryptocurrency
- Trading
---
