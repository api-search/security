---
api_specs:
- filename: beds24-accounts-api-openapi.yml
  format: yaml
  label: Beds24 Accounts API
  slug: beds24-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beds24/openapi/beds24-accounts-api-openapi.yml
- filename: beds24-authentication-api-openapi.yml
  format: yaml
  label: Beds24 Authentication API
  slug: beds24-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beds24/openapi/beds24-authentication-api-openapi.yml
- filename: beds24-bookings-api-openapi.yml
  format: yaml
  label: Beds24 Bookings API
  slug: beds24-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beds24/openapi/beds24-bookings-api-openapi.yml
- filename: beds24-channels-api-openapi.yml
  format: yaml
  label: Beds24 Channels API
  slug: beds24-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beds24/openapi/beds24-channels-api-openapi.yml
- filename: beds24-inventory-api-openapi.yml
  format: yaml
  label: Beds24 Inventory API
  slug: beds24-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beds24/openapi/beds24-inventory-api-openapi.yml
- filename: beds24-invoices-api-openapi.yml
  format: yaml
  label: Beds24 Invoices API
  slug: beds24-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beds24/openapi/beds24-invoices-api-openapi.yml
- filename: beds24-messages-api-openapi.yml
  format: yaml
  label: Beds24 Messages API
  slug: beds24-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beds24/openapi/beds24-messages-api-openapi.yml
- filename: beds24-properties-api-openapi.yml
  format: yaml
  label: Beds24 Properties API
  slug: beds24-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beds24/openapi/beds24-properties-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: beds24.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 11:54:42 2027 GMT
  host: beds24.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 13:42:59 2027 GMT
  host: wiki.beds24.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 11:54:42 2027 GMT
  host: api.beds24.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Beds24 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beds24, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Beds24
provider_slug: beds24
slug: beds24-domain-security
source_filename: beds24-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beds24.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:54:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: wiki.beds24.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:42:59 2027 GMT\n  hsts: false\n- host: api.beds24.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:54:42 2027 GMT\n  hsts: false\ndomains:\n- domain: beds24.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/beds24/security/beds24-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Vacation Rentals
- Hotels
- Channel Manager
- Property Management System
- Booking Engine
- Hospitality
- Reservations
---
