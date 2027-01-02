---
api_specs:
- filename: fleetwire-account-api-openapi.yml
  format: yaml
  label: Fleetwire Account API
  slug: fleetwire-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-account-api-openapi.yml
- filename: fleetwire-bookings-api-openapi.yml
  format: yaml
  label: Fleetwire Bookings API
  slug: fleetwire-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-bookings-api-openapi.yml
- filename: fleetwire-catalog-api-openapi.yml
  format: yaml
  label: Fleetwire Catalog API
  slug: fleetwire-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-catalog-api-openapi.yml
- filename: fleetwire-customers-api-openapi.yml
  format: yaml
  label: Fleetwire Customers API
  slug: fleetwire-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-customers-api-openapi.yml
- filename: fleetwire-listings-api-openapi.yml
  format: yaml
  label: Fleetwire Listings API
  slug: fleetwire-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-listings-api-openapi.yml
- filename: fleetwire-partner-api-charges-api-openapi.yml
  format: yaml
  label: 'Fleetwire Partner API: Charges API'
  slug: fleetwire-partner-api-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partner-api-charges-api-openapi.yml
- filename: fleetwire-partner-api-companies-api-openapi.yml
  format: yaml
  label: 'Fleetwire Partner API: Companies API'
  slug: fleetwire-partner-api-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partner-api-companies-api-openapi.yml
- filename: fleetwire-partner-api-vehicles-and-rentals-api-openapi.yml
  format: yaml
  label: 'Fleetwire Partner API: Vehicles and rentals API'
  slug: fleetwire-partner-api-vehicles-and-rentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partner-api-vehicles-and-rentals-api-openapi.yml
- filename: fleetwire-partnerapicharges-api-openapi.yml
  format: yaml
  label: Fleetwire Partner API Charges API
  slug: fleetwire-partnerapicharges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partnerapicharges-api-openapi.yml
- filename: fleetwire-partnerapicompanies-api-openapi.yml
  format: yaml
  label: Fleetwire Partner API Companies API
  slug: fleetwire-partnerapicompanies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partnerapicompanies-api-openapi.yml
- filename: fleetwire-partnerapivehiclesandrentals-api-openapi.yml
  format: yaml
  label: Fleetwire Partner API Vehicles And Rentals API
  slug: fleetwire-partnerapivehiclesandrentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partnerapivehiclesandrentals-api-openapi.yml
- filename: fleetwire-quotes-api-openapi.yml
  format: yaml
  label: Fleetwire Quotes API
  slug: fleetwire-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-quotes-api-openapi.yml
- filename: fleetwire-webhooks-api-openapi.yml
  format: yaml
  label: Fleetwire Webhooks API
  slug: fleetwire-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-webhooks-api-openapi.yml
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
  domain: fleetwire.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb 28 17:11:21 2027 GMT
  host: fleetwire.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 14:55:24 2027 GMT
  host: docs.fleetwire.io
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
- cert_expires: Jan 29 02:33:18 2027 GMT
  host: api.fleetwire.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fleetwire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fleetwire, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fleetwire
provider_slug: fleetwire
slug: fleetwire-domain-security
source_filename: fleetwire-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fleetwire.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:11:21 2027 GMT\n  hsts: false\n- host: docs.fleetwire.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:55:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.fleetwire.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:33:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fleetwire.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fleetwire/security/fleetwire-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Booking
- Rentals
- Fleet Management
- Software-as-a-Service
---
