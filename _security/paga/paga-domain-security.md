---
api_specs:
- filename: paga-business-api-openapi.yml
  format: yaml
  label: Paga Business API
  slug: paga-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-business-api-openapi.yml
- filename: paga-collect-api-openapi.yml
  format: yaml
  label: Paga Collect API
  slug: paga-collect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-collect-api-openapi.yml
- filename: paga-direct-debit-api-openapi.yml
  format: yaml
  label: Paga Direct Debit API
  slug: paga-direct-debit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-direct-debit-api-openapi.yml
- filename: paga-reference-api-openapi.yml
  format: yaml
  label: Paga Reference API
  slug: paga-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-reference-api-openapi.yml
- filename: paga-airtime-and-data-api-openapi.yml
  format: yaml
  label: Paga Airtime and data API
  slug: paga-airtime-and-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-airtime-and-data-api-openapi.yml
- filename: paga-bank-transfer-ach-wire-and-swift-api-openapi.yml
  format: yaml
  label: Paga Bank Transfer (ACH, Wire and Swift) API
  slug: paga-bank-transfer-ach-wire-and-swift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-bank-transfer-ach-wire-and-swift-api-openapi.yml
- filename: paga-bank-ussd-api-openapi.yml
  format: yaml
  label: Paga Bank USSD API
  slug: paga-bank-ussd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-bank-ussd-api-openapi.yml
- filename: paga-bill-payment-api-openapi.yml
  format: yaml
  label: Paga Bill payment API
  slug: paga-bill-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-bill-payment-api-openapi.yml
- filename: paga-checkout-api-openapi.yml
  format: yaml
  label: Paga Checkout API
  slug: paga-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-checkout-api-openapi.yml
- filename: paga-direct-debit-open-banking-api-openapi.yml
  format: yaml
  label: Paga Direct Debit (Open Banking) API
  slug: paga-direct-debit-open-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-direct-debit-open-banking-api-openapi.yml
- filename: paga-dynamic-virtual-account-api-openapi.yml
  format: yaml
  label: Paga Dynamic virtual account API
  slug: paga-dynamic-virtual-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-dynamic-virtual-account-api-openapi.yml
- filename: paga-money-transfer-api-openapi.yml
  format: yaml
  label: Paga Money transfer API
  slug: paga-money-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-money-transfer-api-openapi.yml
- filename: paga-paga-wallet-api-openapi.yml
  format: yaml
  label: Paga Paga Wallet API
  slug: paga-paga-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-paga-wallet-api-openapi.yml
- filename: paga-refunds-api-openapi.yml
  format: yaml
  label: Paga Refunds API
  slug: paga-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-refunds-api-openapi.yml
- filename: paga-subsidiary-accounts-api-openapi.yml
  format: yaml
  label: Paga Subsidiary Accounts API
  slug: paga-subsidiary-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-subsidiary-accounts-api-openapi.yml
- filename: paga-your-business-account-api-openapi.yml
  format: yaml
  label: Paga Your business account API
  slug: paga-your-business-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-your-business-account-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: paga.com
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mypaga.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 28 13:14:22 2027 GMT
  host: www.paga.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:30:06 2027 GMT
  host: developer-docs.paga.com
  hsts: null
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
- cert_expires: Mar 15 12:19:11 2027 GMT
  host: www.mypaga.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paga Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paga, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Paga
provider_slug: paga
slug: paga-domain-security
source_filename: paga-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paga.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 13:14:22 2027 GMT\n  hsts: null\n- host: developer-docs.paga.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:30:06 2027 GMT\n  hsts: null\n- host: www.mypaga.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 12:19:11 2027 GMT\n  hsts: null\ndomains:\n- domain: paga.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-24'\n    published: false\n- domain: mypaga.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paga/security/paga-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Payments
- Mobile Money
- Fintech
- Collection
- Nigeria
---
