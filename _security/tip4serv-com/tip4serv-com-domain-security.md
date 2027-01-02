---
api_specs:
- filename: tip4serv-com-checkout-api-openapi.yml
  format: yaml
  label: Tip4Serv Checkout API
  slug: tip4serv-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-checkout-api-openapi.yml
- filename: tip4serv-com-customers-api-openapi.yml
  format: yaml
  label: Tip4Serv Customers API
  slug: tip4serv-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-customers-api-openapi.yml
- filename: tip4serv-com-discounts-api-openapi.yml
  format: yaml
  label: Tip4Serv Discounts API
  slug: tip4serv-com-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-discounts-api-openapi.yml
- filename: tip4serv-com-discounts-user-api-openapi.yml
  format: yaml
  label: Tip4Serv Discounts (User) API
  slug: tip4serv-com-discounts-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-discounts-user-api-openapi.yml
- filename: tip4serv-com-partner-connect-api-openapi.yml
  format: yaml
  label: Tip4Serv Partner Connect API
  slug: tip4serv-com-partner-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-partner-connect-api-openapi.yml
- filename: tip4serv-com-payments-api-openapi.yml
  format: yaml
  label: Tip4Serv Payments API
  slug: tip4serv-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-payments-api-openapi.yml
- filename: tip4serv-com-payments-user-api-openapi.yml
  format: yaml
  label: Tip4Serv Payments (User) API
  slug: tip4serv-com-payments-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-payments-user-api-openapi.yml
- filename: tip4serv-com-products-api-openapi.yml
  format: yaml
  label: Tip4Serv Products API
  slug: tip4serv-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-products-api-openapi.yml
- filename: tip4serv-com-servers-api-openapi.yml
  format: yaml
  label: Tip4Serv Servers API
  slug: tip4serv-com-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-servers-api-openapi.yml
- filename: tip4serv-com-store-api-openapi.yml
  format: yaml
  label: Tip4Serv Store API
  slug: tip4serv-com-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-store-api-openapi.yml
- filename: tip4serv-com-subscriptions-api-openapi.yml
  format: yaml
  label: Tip4Serv Subscriptions API
  slug: tip4serv-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-subscriptions-api-openapi.yml
- filename: tip4serv-com-subscriptions-user-api-openapi.yml
  format: yaml
  label: Tip4Serv Subscriptions (User) API
  slug: tip4serv-com-subscriptions-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-subscriptions-user-api-openapi.yml
- filename: tip4serv-com-user-api-openapi.yml
  format: yaml
  label: Tip4Serv User API
  slug: tip4serv-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-user-api-openapi.yml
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
  domain: tip4serv.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 07:36:19 2027 GMT
  host: tip4serv.com
  hsts: false
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 22 07:36:19 2027 GMT
  host: dev.tip4serv.com
  hsts: false
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 22 07:36:19 2027 GMT
  host: api.tip4serv.com
  hsts: null
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tip4Serv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tip4Serv, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tip4Serv
provider_slug: tip4serv-com
slug: tip4serv-com-domain-security
source_filename: tip4serv-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tip4serv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 07:36:19 2027 GMT\n  hsts: false\n- host: dev.tip4serv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 07:36:19 2027 GMT\n  hsts: false\n- host: api.tip4serv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 07:36:19 2027 GMT\n  hsts: null\ndomains:\n- domain: tip4serv.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tip4serv-com/security/tip4serv-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Gaming
- Monetization
- E-Commerce
- Platform
---
