---
api_specs:
- filename: upserve-cashier-payments-api-openapi.yml
  format: yaml
  label: Upserve Cashier Payments API
  slug: upserve-cashier-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-cashier-payments-api-openapi.yml
- filename: upserve-categories-api-openapi.yml
  format: yaml
  label: Upserve Categories API
  slug: upserve-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-categories-api-openapi.yml
- filename: upserve-checks-api-openapi.yml
  format: yaml
  label: Upserve Checks API
  slug: upserve-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-checks-api-openapi.yml
- filename: upserve-day-parts-api-openapi.yml
  format: yaml
  label: Upserve Day Parts API
  slug: upserve-day-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-day-parts-api-openapi.yml
- filename: upserve-employees-api-openapi.yml
  format: yaml
  label: Upserve Employees API
  slug: upserve-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-employees-api-openapi.yml
- filename: upserve-items-api-openapi.yml
  format: yaml
  label: Upserve Items API
  slug: upserve-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-items-api-openapi.yml
- filename: upserve-menu-api-openapi.yml
  format: yaml
  label: Upserve Menu API
  slug: upserve-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-menu-api-openapi.yml
- filename: upserve-modifiers-api-openapi.yml
  format: yaml
  label: Upserve Modifiers API
  slug: upserve-modifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-modifiers-api-openapi.yml
- filename: upserve-orders-api-openapi.yml
  format: yaml
  label: Upserve Orders API
  slug: upserve-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-orders-api-openapi.yml
- filename: upserve-payment-auth-api-openapi.yml
  format: yaml
  label: Upserve Payment Auth API
  slug: upserve-payment-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-payment-auth-api-openapi.yml
- filename: upserve-refunds-api-openapi.yml
  format: yaml
  label: Upserve Refunds API
  slug: upserve-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-refunds-api-openapi.yml
- filename: upserve-tables-api-openapi.yml
  format: yaml
  label: Upserve Tables API
  slug: upserve-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-tables-api-openapi.yml
- filename: upserve-tax-api-openapi.yml
  format: yaml
  label: Upserve Tax API
  slug: upserve-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-tax-api-openapi.yml
- filename: upserve-timesheets-api-openapi.yml
  format: yaml
  label: Upserve Timesheets API
  slug: upserve-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-timesheets-api-openapi.yml
- filename: upserve-trading-day-api-openapi.yml
  format: yaml
  label: Upserve Trading Day API
  slug: upserve-trading-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-trading-day-api-openapi.yml
- filename: upserve-zones-api-openapi.yml
  format: yaml
  label: Upserve Zones API
  slug: upserve-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-zones-api-openapi.yml
- filename: upserve-webhooks-api-openapi.yml
  format: yaml
  label: Upserve Webhooks API
  slug: upserve-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upserve/openapi/upserve-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upserve.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - google
  - miro
hosts:
- cert_expires: Feb 15 17:32:35 2027 GMT
  host: www.upserve.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Upserve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upserve, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Upserve
provider_slug: upserve
slug: upserve-domain-security
source_filename: upserve-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.upserve.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 17:32:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: upserve.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upserve/security/upserve-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Restaurant
- Point-of-Sale
- Payments
- Hospitality
- Restaurant Analytics
- Online Ordering
---
