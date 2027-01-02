---
api_specs:
- filename: loyverse-categories-api-openapi.yml
  format: yaml
  label: Loyverse Categories API
  slug: loyverse-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-categories-api-openapi.yml
- filename: loyverse-customers-api-openapi.yml
  format: yaml
  label: Loyverse Customers API
  slug: loyverse-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-customers-api-openapi.yml
- filename: loyverse-discounts-api-openapi.yml
  format: yaml
  label: Loyverse Discounts API
  slug: loyverse-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-discounts-api-openapi.yml
- filename: loyverse-employees-api-openapi.yml
  format: yaml
  label: Loyverse Employees API
  slug: loyverse-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-employees-api-openapi.yml
- filename: loyverse-inventory-api-openapi.yml
  format: yaml
  label: Loyverse Inventory API
  slug: loyverse-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-inventory-api-openapi.yml
- filename: loyverse-items-api-openapi.yml
  format: yaml
  label: Loyverse Items API
  slug: loyverse-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-items-api-openapi.yml
- filename: loyverse-merchants-api-openapi.yml
  format: yaml
  label: Loyverse Merchants API
  slug: loyverse-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-merchants-api-openapi.yml
- filename: loyverse-modifiers-api-openapi.yml
  format: yaml
  label: Loyverse Modifiers API
  slug: loyverse-modifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-modifiers-api-openapi.yml
- filename: loyverse-payment-types-api-openapi.yml
  format: yaml
  label: Loyverse Payment Types API
  slug: loyverse-payment-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-payment-types-api-openapi.yml
- filename: loyverse-pos-devices-api-openapi.yml
  format: yaml
  label: Loyverse POS Devices API
  slug: loyverse-pos-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-pos-devices-api-openapi.yml
- filename: loyverse-receipts-api-openapi.yml
  format: yaml
  label: Loyverse Receipts API
  slug: loyverse-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-receipts-api-openapi.yml
- filename: loyverse-shifts-api-openapi.yml
  format: yaml
  label: Loyverse Shifts API
  slug: loyverse-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-shifts-api-openapi.yml
- filename: loyverse-stores-api-openapi.yml
  format: yaml
  label: Loyverse Stores API
  slug: loyverse-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-stores-api-openapi.yml
- filename: loyverse-suppliers-api-openapi.yml
  format: yaml
  label: Loyverse Suppliers API
  slug: loyverse-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-suppliers-api-openapi.yml
- filename: loyverse-taxes-api-openapi.yml
  format: yaml
  label: Loyverse Taxes API
  slug: loyverse-taxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-taxes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "globalsign.com"
  - 0 iodef "mailto:dmarc_rua@loyverse.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loyverse.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - stripe
hosts:
- cert_expires: Jul  3 13:30:07 2027 GMT
  host: loyverse.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: developer.loyverse.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: api.loyverse.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Loyverse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loyverse, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Loyverse
provider_slug: loyverse
slug: loyverse-domain-security
source_filename: loyverse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loyverse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 13:30:07 2027 GMT\n  hsts: false\n- host: developer.loyverse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.loyverse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: loyverse.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 iodef \"mailto:dmarc_rua@loyverse.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loyverse/security/loyverse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Point-of-Sale
- Retail
- Inventory
- Cafe and Restaurant
- Loyalty
- Payments
- Commerce
---
