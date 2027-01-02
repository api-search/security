---
api_specs:
- filename: sila-money-accounts-api-openapi.yml
  format: yaml
  label: Sila Accounts API
  slug: sila-money-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sila-money/openapi/sila-money-accounts-api-openapi.yml
- filename: sila-money-identity-api-openapi.yml
  format: yaml
  label: Sila Identity API
  slug: sila-money-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sila-money/openapi/sila-money-identity-api-openapi.yml
- filename: sila-money-payment-methods-api-openapi.yml
  format: yaml
  label: Sila Payment Methods API
  slug: sila-money-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sila-money/openapi/sila-money-payment-methods-api-openapi.yml
- filename: sila-money-payments-api-openapi.yml
  format: yaml
  label: Sila Payments API
  slug: sila-money-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sila-money/openapi/sila-money-payments-api-openapi.yml
- filename: sila-money-wallets-api-openapi.yml
  format: yaml
  label: Sila Wallets API
  slug: sila-money-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sila-money/openapi/sila-money-wallets-api-openapi.yml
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
  domain: silamoney.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 23:45:08 2027 GMT
  host: www.silamoney.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 29 23:59:59 2027 GMT
  host: api.silamoney.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 07:06:37 2027 GMT
  host: docs.silamoney.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: Sila Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sila, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sila
provider_slug: sila-money
slug: sila-money-domain-security
source_filename: sila-money-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.silamoney.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:45:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.silamoney.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.silamoney.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 07:06:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: silamoney.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sila-money/security/sila-money-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Embedded Finance
- Banking as a Service
- Payments
- Digital Wallet
- ACH
- KYC
- KYB
- Money Transfer
- Fintech
- Banking API
- Virtual Accounts
---
