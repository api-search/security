---
api_specs:
- filename: openpay-cards-api-openapi.yml
  format: yaml
  label: Openpay Cards API
  slug: openpay-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-cards-api-openapi.yml
- filename: openpay-charges-api-openapi.yml
  format: yaml
  label: Openpay Charges API
  slug: openpay-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-charges-api-openapi.yml
- filename: openpay-customers-api-openapi.yml
  format: yaml
  label: Openpay Customers API
  slug: openpay-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-customers-api-openapi.yml
- filename: openpay-fees-api-openapi.yml
  format: yaml
  label: Openpay Fees API
  slug: openpay-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-fees-api-openapi.yml
- filename: openpay-payouts-api-openapi.yml
  format: yaml
  label: Openpay Payouts API
  slug: openpay-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-payouts-api-openapi.yml
- filename: openpay-plans-api-openapi.yml
  format: yaml
  label: Openpay Plans API
  slug: openpay-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-plans-api-openapi.yml
- filename: openpay-subscriptions-api-openapi.yml
  format: yaml
  label: Openpay Subscriptions API
  slug: openpay-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-subscriptions-api-openapi.yml
- filename: openpay-tokens-api-openapi.yml
  format: yaml
  label: Openpay Tokens API
  slug: openpay-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-tokens-api-openapi.yml
- filename: openpay-transfers-api-openapi.yml
  format: yaml
  label: Openpay Transfers API
  slug: openpay-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-transfers-api-openapi.yml
- filename: openpay-webhooks-api-openapi.yml
  format: yaml
  label: Openpay Webhooks API
  slug: openpay-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-webhooks-api-openapi.yml
- filename: openpay-bank-accounts-api-openapi.yml
  format: yaml
  label: Openpay Bank Accounts API
  slug: openpay-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpay/openapi/openpay-bank-accounts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openpay.mx
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: www.openpay.mx
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: documents.openpay.mx
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: api.openpay.mx
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Openpay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Openpay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Openpay
provider_slug: openpay
slug: openpay-domain-security
source_filename: openpay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openpay.mx\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: documents.openpay.mx\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.openpay.mx\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: openpay.mx\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openpay/security/openpay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Cards
- SPEI
- Subscription
---
