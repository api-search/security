---
api_specs:
- filename: finditparts-addresses-api-openapi.yml
  format: yaml
  label: FinditParts Addresses API
  slug: finditparts-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-addresses-api-openapi.yml
- filename: finditparts-carts-api-openapi.yml
  format: yaml
  label: FinditParts Carts API
  slug: finditparts-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-carts-api-openapi.yml
- filename: finditparts-orders-api-openapi.yml
  format: yaml
  label: FinditParts Orders API
  slug: finditparts-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-orders-api-openapi.yml
- filename: finditparts-partners-api-openapi.yml
  format: yaml
  label: FinditParts Partners API
  slug: finditparts-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-partners-api-openapi.yml
- filename: finditparts-products-api-openapi.yml
  format: yaml
  label: FinditParts Products API
  slug: finditparts-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-products-api-openapi.yml
- filename: finditparts-reseller-customer-sessions-api-openapi.yml
  format: yaml
  label: FinditParts Reseller Customer Sessions API
  slug: finditparts-reseller-customer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-reseller-customer-sessions-api-openapi.yml
- filename: finditparts-reseller-customers-api-openapi.yml
  format: yaml
  label: FinditParts Reseller Customers API
  slug: finditparts-reseller-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-reseller-customers-api-openapi.yml
- filename: finditparts-sessions-api-openapi.yml
  format: yaml
  label: FinditParts Sessions API
  slug: finditparts-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-sessions-api-openapi.yml
- filename: finditparts-shipping-api-openapi.yml
  format: yaml
  label: FinditParts Shipping API
  slug: finditparts-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-shipping-api-openapi.yml
- filename: finditparts-users-api-openapi.yml
  format: yaml
  label: FinditParts Users API
  slug: finditparts-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-users-api-openapi.yml
- filename: finditparts-variants-api-openapi.yml
  format: yaml
  label: FinditParts Variants API
  slug: finditparts-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finditparts/openapi/finditparts-variants-api-openapi.yml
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
  domain: finditparts.com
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
  - postman
hosts:
- cert_expires: Feb 10 00:21:55 2027 GMT
  host: www.finditparts.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: finditparts.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FinditParts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FinditParts, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FinditParts
provider_slug: finditparts
slug: finditparts-domain-security
source_filename: finditparts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.finditparts.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:21:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: finditparts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: finditparts.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finditparts/security/finditparts-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Marketplace
- Automotive
- Parts
- Heavy Duty Trucking
- Fleet Management
- Logistics
- Commerce
- Catalog
- Order
- Shipping
---
