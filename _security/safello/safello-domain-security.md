---
api_specs:
- filename: safello-account-api-openapi.yml
  format: yaml
  label: Safello Account API
  slug: safello-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safello/openapi/safello-account-api-openapi.yml
- filename: safello-auth-api-openapi.yml
  format: yaml
  label: Safello Auth API
  slug: safello-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safello/openapi/safello-auth-api-openapi.yml
- filename: safello-compliance-api-openapi.yml
  format: yaml
  label: Safello Compliance API
  slug: safello-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safello/openapi/safello-compliance-api-openapi.yml
- filename: safello-market-api-openapi.yml
  format: yaml
  label: Safello Market API
  slug: safello-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safello/openapi/safello-market-api-openapi.yml
- filename: safello-orders-api-openapi.yml
  format: yaml
  label: Safello Orders API
  slug: safello-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safello/openapi/safello-orders-api-openapi.yml
- filename: safello-prices-api-openapi.yml
  format: yaml
  label: Safello Prices API
  slug: safello-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safello/openapi/safello-prices-api-openapi.yml
- filename: safello-wallet-api-openapi.yml
  format: yaml
  label: Safello Wallet API
  slug: safello-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safello/openapi/safello-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: safello.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb 18 14:07:15 2027 GMT
  host: safello.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: app.safello.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: api.safello.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Safello Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Safello, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Safello
provider_slug: safello
slug: safello-domain-security
source_filename: safello-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: safello.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 14:07:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.safello.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.safello.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: safello.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/safello/security/safello-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Cryptocurrency
- Bitcoin
- Brokerage
- Payments
- Sweden
- Trading
- KYC
- BankID
- Financial Services
---
