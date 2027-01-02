---
api_specs:
- filename: fudo-discounts-api-openapi.yml
  format: yaml
  label: Fudo Discounts API
  slug: fudo-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-discounts-api-openapi.yml
- filename: fudo-expense-categories-api-openapi.yml
  format: yaml
  label: Fudo Expense Categories API
  slug: fudo-expense-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-expense-categories-api-openapi.yml
- filename: fudo-expenses-api-openapi.yml
  format: yaml
  label: Fudo Expenses API
  slug: fudo-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-expenses-api-openapi.yml
- filename: fudo-ingredients-api-openapi.yml
  format: yaml
  label: Fudo Ingredients API
  slug: fudo-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-ingredients-api-openapi.yml
- filename: fudo-items-api-openapi.yml
  format: yaml
  label: Fudo Items API
  slug: fudo-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-items-api-openapi.yml
- filename: fudo-kitchens-api-openapi.yml
  format: yaml
  label: Fudo Kitchens API
  slug: fudo-kitchens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-kitchens-api-openapi.yml
- filename: fudo-payment-methods-api-openapi.yml
  format: yaml
  label: Fudo Payment Methods API
  slug: fudo-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-payment-methods-api-openapi.yml
- filename: fudo-payments-api-openapi.yml
  format: yaml
  label: Fudo Payments API
  slug: fudo-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-payments-api-openapi.yml
- filename: fudo-product-categories-api-openapi.yml
  format: yaml
  label: Fudo Product Categories API
  slug: fudo-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-product-categories-api-openapi.yml
- filename: fudo-product-modifiers-api-openapi.yml
  format: yaml
  label: Fudo Product Modifiers API
  slug: fudo-product-modifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-product-modifiers-api-openapi.yml
- filename: fudo-products-api-openapi.yml
  format: yaml
  label: Fudo Products API
  slug: fudo-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-products-api-openapi.yml
- filename: fudo-providers-api-openapi.yml
  format: yaml
  label: Fudo Providers API
  slug: fudo-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-providers-api-openapi.yml
- filename: fudo-roles-api-openapi.yml
  format: yaml
  label: Fudo Roles API
  slug: fudo-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-roles-api-openapi.yml
- filename: fudo-rooms-api-openapi.yml
  format: yaml
  label: Fudo Rooms API
  slug: fudo-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-rooms-api-openapi.yml
- filename: fudo-sales-api-openapi.yml
  format: yaml
  label: Fudo Sales API
  slug: fudo-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-sales-api-openapi.yml
- filename: fudo-subitems-api-openapi.yml
  format: yaml
  label: Fudo Subitems API
  slug: fudo-subitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-subitems-api-openapi.yml
- filename: fudo-tables-api-openapi.yml
  format: yaml
  label: Fudo Tables API
  slug: fudo-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-tables-api-openapi.yml
- filename: fudo-users-api-openapi.yml
  format: yaml
  label: Fudo Users API
  slug: fudo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-users-api-openapi.yml
- filename: fudo-customers-api-openapi.yml
  format: yaml
  label: Fudo Customers API
  slug: fudo-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fudo/openapi/fudo-customers-api-openapi.yml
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
  domain: fu.do
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - slack
hosts:
- cert_expires: Feb 18 10:12:06 2027 GMT
  host: dev.fu.do
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 27 05:15:08 2027 GMT
  host: fu.do
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 30 00:17:44 2027 GMT
  host: api.fu.do
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fudo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fudo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fudo
provider_slug: fudo
slug: fudo-domain-security
source_filename: fudo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dev.fu.do\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:12:06 2027 GMT\n  hsts: null\n- host: fu.do\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 05:15:08 2027 GMT\n  hsts: null\n- host: api.fu.do\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 30 00:17:44 2027 GMT\n  hsts: null\ndomains:\n- domain: fu.do\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fudo/security/fudo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Restaurant
- Point-of-Sale
- Hospitality
- Food and Beverage
- Payments
- Inventory
- Latin America
- Software-as-a-Service
---
