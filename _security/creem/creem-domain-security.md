---
api_specs:
- filename: creem-checkouts-api-openapi.yml
  format: yaml
  label: Creem Checkouts API
  slug: creem-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creem/openapi/creem-checkouts-api-openapi.yml
- filename: creem-customers-api-openapi.yml
  format: yaml
  label: Creem Customers API
  slug: creem-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creem/openapi/creem-customers-api-openapi.yml
- filename: creem-discounts-api-openapi.yml
  format: yaml
  label: Creem Discounts API
  slug: creem-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creem/openapi/creem-discounts-api-openapi.yml
- filename: creem-licenses-api-openapi.yml
  format: yaml
  label: Creem Licenses API
  slug: creem-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creem/openapi/creem-licenses-api-openapi.yml
- filename: creem-products-api-openapi.yml
  format: yaml
  label: Creem Products API
  slug: creem-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creem/openapi/creem-products-api-openapi.yml
- filename: creem-subscriptions-api-openapi.yml
  format: yaml
  label: Creem Subscriptions API
  slug: creem-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creem/openapi/creem-subscriptions-api-openapi.yml
- filename: creem-transactions-api-openapi.yml
  format: yaml
  label: Creem Transactions API
  slug: creem-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creem/openapi/creem-transactions-api-openapi.yml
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
  domain: creem.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
hosts:
- cert_expires: Feb  3 13:01:47 2027 GMT
  host: www.creem.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 03:55:00 2027 GMT
  host: docs.creem.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 17:04:56 2027 GMT
  host: api.creem.io
  hsts: false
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
name: Creem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Creem, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Creem
provider_slug: creem
slug: creem-domain-security
source_filename: creem-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.creem.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:01:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.creem.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 03:55:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.creem.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:04:56 2027 GMT\n  hsts: false\ndomains:\n- domain: creem.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/creem/security/creem-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Merchant of Record
- Subscription
- Software-as-a-Service
- Billing
---
