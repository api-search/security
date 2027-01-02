---
api_specs:
- filename: samcart-charges-api-openapi.yml
  format: yaml
  label: SamCart Charges API
  slug: samcart-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samcart/openapi/samcart-charges-api-openapi.yml
- filename: samcart-customers-api-openapi.yml
  format: yaml
  label: SamCart Customers API
  slug: samcart-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samcart/openapi/samcart-customers-api-openapi.yml
- filename: samcart-orders-api-openapi.yml
  format: yaml
  label: SamCart Orders API
  slug: samcart-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samcart/openapi/samcart-orders-api-openapi.yml
- filename: samcart-products-api-openapi.yml
  format: yaml
  label: SamCart Products API
  slug: samcart-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samcart/openapi/samcart-products-api-openapi.yml
- filename: samcart-refunds-api-openapi.yml
  format: yaml
  label: SamCart Refunds API
  slug: samcart-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samcart/openapi/samcart-refunds-api-openapi.yml
- filename: samcart-subscriptions-api-openapi.yml
  format: yaml
  label: SamCart Subscriptions API
  slug: samcart-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samcart/openapi/samcart-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: samcart.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - hubspot
hosts:
- cert_expires: Feb  7 14:47:44 2027 GMT
  host: www.samcart.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: developer.samcart.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: api.samcart.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SamCart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SamCart, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SamCart
provider_slug: samcart
slug: samcart-domain-security
source_filename: samcart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.samcart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:47:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.samcart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: false\n- host: api.samcart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: samcart.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/samcart/security/samcart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Checkout
- Payments
- Subscription
- Digital Products
- Courses
---
