---
api_specs:
- filename: veem-attachment-controller-api-openapi.yml
  format: yaml
  label: Veem Attachment Controller API
  slug: veem-attachment-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-attachment-controller-api-openapi.yml
- filename: veem-bank-account-controller-api-openapi.yml
  format: yaml
  label: Veem Bank Account Controller API
  slug: veem-bank-account-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-bank-account-controller-api-openapi.yml
- filename: veem-beneficial-owner-information-controller-api-openapi.yml
  format: yaml
  label: Veem Beneficial Owner Information Controller API
  slug: veem-beneficial-owner-information-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-beneficial-owner-information-controller-api-openapi.yml
- filename: veem-claimless-payment-controller-api-openapi.yml
  format: yaml
  label: Veem Claimless Payment Controller API
  slug: veem-claimless-payment-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-claimless-payment-controller-api-openapi.yml
- filename: veem-contact-controller-api-openapi.yml
  format: yaml
  label: Veem Contact Controller API
  slug: veem-contact-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-contact-controller-api-openapi.yml
- filename: veem-crypto-wallet-controller-api-openapi.yml
  format: yaml
  label: Veem Crypto Wallet Controller API
  slug: veem-crypto-wallet-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-crypto-wallet-controller-api-openapi.yml
- filename: veem-customer-controller-api-openapi.yml
  format: yaml
  label: Veem Customer Controller API
  slug: veem-customer-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-customer-controller-api-openapi.yml
- filename: veem-exchange-rate-controller-api-openapi.yml
  format: yaml
  label: Veem Exchange Rate Controller API
  slug: veem-exchange-rate-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-exchange-rate-controller-api-openapi.yml
- filename: veem-invoice-controller-api-openapi.yml
  format: yaml
  label: Veem Invoice Controller API
  slug: veem-invoice-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-invoice-controller-api-openapi.yml
- filename: veem-meta-controller-api-openapi.yml
  format: yaml
  label: Veem Meta Controller API
  slug: veem-meta-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-meta-controller-api-openapi.yml
- filename: veem-open-account-controller-api-openapi.yml
  format: yaml
  label: Veem Open Account Controller API
  slug: veem-open-account-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-open-account-controller-api-openapi.yml
- filename: veem-payment-controller-api-openapi.yml
  format: yaml
  label: Veem Payment Controller API
  slug: veem-payment-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-payment-controller-api-openapi.yml
- filename: veem-wallet-controller-api-openapi.yml
  format: yaml
  label: Veem Wallet Controller API
  slug: veem-wallet-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-wallet-controller-api-openapi.yml
- filename: veem-webhook-controller-api-openapi.yml
  format: yaml
  label: Veem Webhook Controller API
  slug: veem-webhook-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veem/openapi/veem-webhook-controller-api-openapi.yml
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
  domain: veem.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - openai
  - postman
hosts:
- cert_expires: Mar  1 22:56:18 2027 GMT
  host: www.veem.com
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
- cert_expires: Jan 28 22:46:32 2027 GMT
  host: developer.veem.com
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
- cert_expires: Feb 13 06:24:01 2027 GMT
  host: api.veem.com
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
name: Veem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veem, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Veem
provider_slug: veem
slug: veem-domain-security
source_filename: veem-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.veem.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 22:56:18 2027 GMT\n  hsts: null\n- host: developer.veem.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:46:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.veem.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:24:01 2027 GMT\n  hsts: null\ndomains:\n- domain: veem.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - openai\n\
  \  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veem/security/veem-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- B2B Payments
- Cross-Border Payments
- Invoicing
- Wallets
- Fintech
- Global Payments
---
