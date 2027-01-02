---
api_specs:
- filename: getaround-cars-api-openapi.yml
  format: yaml
  label: Getaround Cars API
  slug: getaround-cars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-cars-api-openapi.yml
- filename: getaround-checkouts-api-openapi.yml
  format: yaml
  label: Getaround Checkouts API
  slug: getaround-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-checkouts-api-openapi.yml
- filename: getaround-driverinvoicingdata-api-openapi.yml
  format: yaml
  label: Getaround Driver Invoicing Data API
  slug: getaround-driverinvoicingdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-driverinvoicingdata-api-openapi.yml
- filename: getaround-invoices-api-openapi.yml
  format: yaml
  label: Getaround Invoices API
  slug: getaround-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-invoices-api-openapi.yml
- filename: getaround-messages-api-openapi.yml
  format: yaml
  label: Getaround Messages API
  slug: getaround-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-messages-api-openapi.yml
- filename: getaround-payouts-api-openapi.yml
  format: yaml
  label: Getaround Payouts API
  slug: getaround-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-payouts-api-openapi.yml
- filename: getaround-rentals-api-openapi.yml
  format: yaml
  label: Getaround Rentals API
  slug: getaround-rentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-rentals-api-openapi.yml
- filename: getaround-unavailabilities-api-openapi.yml
  format: yaml
  label: Getaround Unavailabilities API
  slug: getaround-unavailabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-unavailabilities-api-openapi.yml
- filename: getaround-users-api-openapi.yml
  format: yaml
  label: Getaround Users API
  slug: getaround-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-users-api-openapi.yml
- filename: getaround-check-ins-api-openapi.yml
  format: yaml
  label: Getaround Check Ins API
  slug: getaround-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-check-ins-api-openapi.yml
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
  domain: getaround.com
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
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  8 05:18:09 2027 GMT
  host: getaround.com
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
- cert_expires: Mar  8 05:18:09 2027 GMT
  host: api-eu.getaround.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Getaround Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Getaround, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Getaround
provider_slug: getaround
slug: getaround-domain-security
source_filename: getaround-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getaround.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:18:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-eu.getaround.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:18:09 2027 GMT\n  hsts: null\ndomains:\n- domain: getaround.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/getaround/security/getaround-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Car Sharing
- Mobility
- Connected Vehicles
- Fleet Management
- Peer-to-Peer
- Discontinued
- Defunct
---
