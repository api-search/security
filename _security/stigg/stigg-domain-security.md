---
api_specs:
- filename: stigg-coupons-api-openapi.yml
  format: yaml
  label: Stigg Coupons API
  slug: stigg-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stigg/openapi/stigg-coupons-api-openapi.yml
- filename: stigg-customers-api-openapi.yml
  format: yaml
  label: Stigg Customers API
  slug: stigg-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stigg/openapi/stigg-customers-api-openapi.yml
- filename: stigg-subscriptions-api-openapi.yml
  format: yaml
  label: Stigg Subscriptions API
  slug: stigg-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stigg/openapi/stigg-subscriptions-api-openapi.yml
- filename: stigg-usage-api-openapi.yml
  format: yaml
  label: Stigg Usage API
  slug: stigg-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stigg/openapi/stigg-usage-api-openapi.yml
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
  domain: stigg.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - notion
hosts:
- cert_expires: Mar  8 13:11:07 2027 GMT
  host: www.stigg.io
  hsts: false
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
- cert_expires: Jan 28 15:19:25 2027 GMT
  host: docs.stigg.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: May 28 00:17:25 2027 GMT
  host: api.stigg.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stigg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stigg, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Stigg
provider_slug: stigg
slug: stigg-domain-security
source_filename: stigg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stigg.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 13:11:07 2027 GMT\n  hsts: false\n- host: docs.stigg.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:19:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.stigg.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 00:17:25 2027 GMT\n  hsts: null\ndomains:\n- domain: stigg.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stigg/security/stigg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- FinOps
- Pricing
- Billing
- Entitlements
- Usage-Based Billing
- Feature Flags
- Product-Led Growth
- Subscription
- Software-as-a-Service
- GraphQL
- REST
---
