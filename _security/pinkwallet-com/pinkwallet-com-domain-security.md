---
api_specs:
- filename: pinkwallet-com-balances-api-openapi.yml
  format: yaml
  label: PinkWallet Balances API
  slug: pinkwallet-com-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-balances-api-openapi.yml
- filename: pinkwallet-com-bank-accounts-api-openapi.yml
  format: yaml
  label: PinkWallet Bank Accounts API
  slug: pinkwallet-com-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-bank-accounts-api-openapi.yml
- filename: pinkwallet-com-buy-crypto-api-openapi.yml
  format: yaml
  label: PinkWallet Buy Crypto API
  slug: pinkwallet-com-buy-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-buy-crypto-api-openapi.yml
- filename: pinkwallet-com-convert-api-openapi.yml
  format: yaml
  label: PinkWallet Convert API
  slug: pinkwallet-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-convert-api-openapi.yml
- filename: pinkwallet-com-payment-links-api-openapi.yml
  format: yaml
  label: PinkWallet Payment Links API
  slug: pinkwallet-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-payment-links-api-openapi.yml
- filename: pinkwallet-com-transactions-api-openapi.yml
  format: yaml
  label: PinkWallet Transactions API
  slug: pinkwallet-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-transactions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pinkwallet.com
  spf: true
hosts:
- cert_expires: Jan 25 16:59:40 2027 GMT
  host: pinkwallet.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PinkWallet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PinkWallet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PinkWallet
provider_slug: pinkwallet-com
slug: pinkwallet-com-domain-security
source_filename: pinkwallet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinkwallet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 16:59:40 2027 GMT\n  hsts: null\ndomains:\n- domain: pinkwallet.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinkwallet-com/security/pinkwallet-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fintech
- Banking
- Payments
- Artificial Intelligence
- Cryptocurrency
---
