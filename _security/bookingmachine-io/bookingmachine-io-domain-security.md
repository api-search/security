---
api_specs:
- filename: bookingmachine-io-account-api-openapi.yml
  format: yaml
  label: BookingMachine Account API
  slug: bookingmachine-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-account-api-openapi.yml
- filename: bookingmachine-io-booking-api-openapi.yml
  format: yaml
  label: BookingMachine Booking API
  slug: bookingmachine-io-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-booking-api-openapi.yml
- filename: bookingmachine-io-businesses-api-openapi.yml
  format: yaml
  label: BookingMachine Businesses API
  slug: bookingmachine-io-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-businesses-api-openapi.yml
- filename: bookingmachine-io-partner-api-openapi.yml
  format: yaml
  label: BookingMachine Partner API
  slug: bookingmachine-io-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-partner-api-openapi.yml
- filename: bookingmachine-io-prices-and-times-api-openapi.yml
  format: yaml
  label: BookingMachine Prices and times API
  slug: bookingmachine-io-prices-and-times-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-prices-and-times-api-openapi.yml
- filename: bookingmachine-io-reviews-api-openapi.yml
  format: yaml
  label: BookingMachine Reviews API
  slug: bookingmachine-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-reviews-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bookingmachine.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 05:25:04 2027 GMT
  host: bookingmachine.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BookingMachine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BookingMachine, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BookingMachine
provider_slug: bookingmachine-io
slug: bookingmachine-io-domain-security
source_filename: bookingmachine-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bookingmachine.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 05:25:04 2027 GMT\n  hsts: false\ndomains:\n- domain: bookingmachine.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bookingmachine-io/security/bookingmachine-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Booking
- Scheduling
- Appointments
- Local Services
- Quotes
- Payments
- MCP
- AI Agents
---
