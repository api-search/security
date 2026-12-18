---
api_specs:
- filename: grey-developer-api-openapi.yml
  format: yaml
  label: Grey Developer API
  slug: grey-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-developer-api-openapi.yml
- filename: grey-reference-data-api-openapi.yml
  format: yaml
  label: Grey Reference Data API
  slug: grey-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-reference-data-api-openapi.yml
- filename: grey-sandbox-api-openapi.yml
  format: yaml
  label: Grey Sandbox API
  slug: grey-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-sandbox-api-openapi.yml
- filename: grey-transactions-api-openapi.yml
  format: yaml
  label: Grey Transactions API
  slug: grey-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-transactions-api-openapi.yml
- filename: grey-wallets-api-openapi.yml
  format: yaml
  label: Grey Wallets API
  slug: grey-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-wallets-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: grey.co
  spf: true
hosts:
- cert_expires: Jan 24 10:17:28 2027 GMT
  host: grey.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Grey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Grey, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Grey
provider_slug: grey
slug: grey-domain-security
source_filename: grey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grey.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 10:17:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: grey.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grey/security/grey-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Cross-Border Payments
- Money Transfer
- Multi-Currency Accounts
- Payouts
- Stablecoins
- Virtual Cards
- Africa
---
