---
api_specs:
- filename: spoton-availability-api-openapi.yml
  format: yaml
  label: SpotOn Availability API
  slug: spoton-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-availability-api-openapi.yml
- filename: spoton-cash-deposits-api-openapi.yml
  format: yaml
  label: SpotOn Cash Deposits API
  slug: spoton-cash-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-cash-deposits-api-openapi.yml
- filename: spoton-employees-api-openapi.yml
  format: yaml
  label: SpotOn Employees API
  slug: spoton-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-employees-api-openapi.yml
- filename: spoton-job-positions-api-openapi.yml
  format: yaml
  label: SpotOn Job Positions API
  slug: spoton-job-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-job-positions-api-openapi.yml
- filename: spoton-locations-api-openapi.yml
  format: yaml
  label: SpotOn Locations API
  slug: spoton-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-locations-api-openapi.yml
- filename: spoton-menu-items-api-openapi.yml
  format: yaml
  label: SpotOn Menu Items API
  slug: spoton-menu-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-menu-items-api-openapi.yml
- filename: spoton-order-types-api-openapi.yml
  format: yaml
  label: SpotOn Order Types API
  slug: spoton-order-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-order-types-api-openapi.yml
- filename: spoton-orders-api-openapi.yml
  format: yaml
  label: SpotOn Orders API
  slug: spoton-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-orders-api-openapi.yml
- filename: spoton-paid-in-outs-api-openapi.yml
  format: yaml
  label: SpotOn Paid In Outs API
  slug: spoton-paid-in-outs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-paid-in-outs-api-openapi.yml
- filename: spoton-payment-options-api-openapi.yml
  format: yaml
  label: SpotOn Payment Options API
  slug: spoton-payment-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-payment-options-api-openapi.yml
- filename: spoton-report-categories-api-openapi.yml
  format: yaml
  label: SpotOn Report Categories API
  slug: spoton-report-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-report-categories-api-openapi.yml
- filename: spoton-reservations-api-openapi.yml
  format: yaml
  label: SpotOn Reservations API
  slug: spoton-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-reservations-api-openapi.yml
- filename: spoton-restaurants-api-openapi.yml
  format: yaml
  label: SpotOn Restaurants API
  slug: spoton-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-restaurants-api-openapi.yml
- filename: spoton-time-clock-entries-api-openapi.yml
  format: yaml
  label: SpotOn Time Clock Entries API
  slug: spoton-time-clock-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-time-clock-entries-api-openapi.yml
- filename: spoton-waitlist-api-openapi.yml
  format: yaml
  label: SpotOn Waitlist API
  slug: spoton-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoton/openapi/spoton-waitlist-api-openapi.yml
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
  domain: spoton.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: seatninja.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - microsoft
  - twilio
hosts:
- cert_expires: Feb  9 04:42:22 2027 GMT
  host: www.spoton.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 05:59:41 2027 GMT
  host: developers.spoton.com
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
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: api.seatninja.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SpotOn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpotOn, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SpotOn
provider_slug: spoton
slug: spoton-domain-security
source_filename: spoton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spoton.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:42:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.spoton.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:59:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.seatninja.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: spoton.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - slack\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: seatninja.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spoton/security/spoton-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Point-of-Sale
- Payments
- Online Ordering
- Reservations
- Reporting
---
