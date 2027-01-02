---
api_specs:
- filename: koin-access-api-openapi.yml
  format: yaml
  label: Koin Access API
  slug: koin-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-access-api-openapi.yml
- filename: koin-account-take-over-services-api-openapi.yml
  format: yaml
  label: Koin Account Take Over Services API
  slug: koin-account-take-over-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-account-take-over-services-api-openapi.yml
- filename: koin-availability-services-api-openapi.yml
  format: yaml
  label: Koin Availability Services API
  slug: koin-availability-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-availability-services-api-openapi.yml
- filename: koin-communication-services-api-openapi.yml
  format: yaml
  label: Koin Communication Services API
  slug: koin-communication-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-communication-services-api-openapi.yml
- filename: koin-ecommerce-api-openapi.yml
  format: yaml
  label: Koin Ecommerce API
  slug: koin-ecommerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-ecommerce-api-openapi.yml
- filename: koin-notification-services-sales-api-openapi.yml
  format: yaml
  label: Koin Notification Services Sales API
  slug: koin-notification-services-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-notification-services-sales-api-openapi.yml
- filename: koin-onboarding-services-api-openapi.yml
  format: yaml
  label: Koin Onboarding Services API
  slug: koin-onboarding-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-onboarding-services-api-openapi.yml
- filename: koin-payment-services-api-openapi.yml
  format: yaml
  label: Koin Payment Services API
  slug: koin-payment-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-payment-services-api-openapi.yml
- filename: koin-payout-services-api-openapi.yml
  format: yaml
  label: Koin Payout Services API
  slug: koin-payout-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-payout-services-api-openapi.yml
- filename: koin-recipient-services-account-api-openapi.yml
  format: yaml
  label: Koin Recipient Services Account API
  slug: koin-recipient-services-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-recipient-services-account-api-openapi.yml
- filename: koin-refund-services-api-openapi.yml
  format: yaml
  label: Koin Refund Services API
  slug: koin-refund-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-refund-services-api-openapi.yml
- filename: koin-support-services-api-openapi.yml
  format: yaml
  label: Koin Support Services API
  slug: koin-support-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-support-services-api-openapi.yml
- filename: koin-tokenize-services-api-openapi.yml
  format: yaml
  label: Koin Tokenize Services API
  slug: koin-tokenize-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-tokenize-services-api-openapi.yml
- filename: koin-payment-request-api-openapi.yml
  format: yaml
  label: Koin Payment Request API
  slug: koin-payment-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koin/openapi/koin-payment-request-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: koin.com.br
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: koin.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 25 11:32:54 2027 GMT
  host: www.koin.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 08:20:28 2027 GMT
  host: api-docs.koin.com.br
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
- host: www.sp-api.koin.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Koin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Koin, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Koin
provider_slug: koin
slug: koin-domain-security
source_filename: koin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.koin.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 11:32:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.koin.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:20:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.sp-api.koin.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: koin.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: koin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/koin/security/koin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fraud Prevention
- Buy Now Pay Later
- Pix
- E-Commerce
- Financial Services
- Brazil
- Latin America
- Checkout
- Company
---
