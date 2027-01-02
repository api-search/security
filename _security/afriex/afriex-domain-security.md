---
api_specs:
- filename: afriex-balance-api-openapi.yml
  format: yaml
  label: Afriex Balance API
  slug: afriex-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriex/openapi/afriex-balance-api-openapi.yml
- filename: afriex-checkout-sessions-api-openapi.yml
  format: yaml
  label: Afriex Checkout Sessions API
  slug: afriex-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriex/openapi/afriex-checkout-sessions-api-openapi.yml
- filename: afriex-customers-api-openapi.yml
  format: yaml
  label: Afriex Customers API
  slug: afriex-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriex/openapi/afriex-customers-api-openapi.yml
- filename: afriex-media-api-openapi.yml
  format: yaml
  label: Afriex Media API
  slug: afriex-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriex/openapi/afriex-media-api-openapi.yml
- filename: afriex-payment-methods-api-openapi.yml
  format: yaml
  label: Afriex Payment Methods API
  slug: afriex-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriex/openapi/afriex-payment-methods-api-openapi.yml
- filename: afriex-rates-api-openapi.yml
  format: yaml
  label: Afriex Rates API
  slug: afriex-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriex/openapi/afriex-rates-api-openapi.yml
- filename: afriex-sme-registration-api-openapi.yml
  format: yaml
  label: Afriex SME Registration API
  slug: afriex-sme-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriex/openapi/afriex-sme-registration-api-openapi.yml
- filename: afriex-transactions-api-openapi.yml
  format: yaml
  label: Afriex Transactions API
  slug: afriex-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriex/openapi/afriex-transactions-api-openapi.yml
- filename: afriex-webhooks-api-openapi.yml
  format: yaml
  label: Afriex Webhooks API
  slug: afriex-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriex/openapi/afriex-webhooks-api-openapi.yml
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
  domain: afriex.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb  9 02:43:25 2027 GMT
  host: www.afriex.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 22:57:31 2027 GMT
  host: docs.afriex.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 10:53:08 2027 GMT
  host: mcp.afriex.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Afriex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Afriex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Afriex
provider_slug: afriex
slug: afriex-domain-security
source_filename: afriex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.afriex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:43:25 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.afriex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:57:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.afriex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:53:08 2027 GMT\n  hsts: null\ndomains:\n- domain: afriex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/afriex/security/afriex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Remittances
- Cross-Border Payments
- Fintech
- Financial Services
- Foreign Exchange
- Mobile Money
- Money Transfer
- Africa
- Stablecoins
- Virtual Accounts
- Webhook
- A2A
---
