---
api_specs:
- filename: rentalcal-com-public-api-openapi.yml
  format: yaml
  label: RentalCal Public API
  slug: rentalcal-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentalcal-com/openapi/rentalcal-com-public-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rentalcal.com
  spf: true
hosts:
- cert_expires: Dec 25 18:57:22 2026 GMT
  host: rentalcal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RentalCal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RentalCal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RentalCal
provider_slug: rentalcal-com
slug: rentalcal-com-domain-security
source_filename: rentalcal-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rentalcal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 18:57:22 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rentalcal.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rentalcal-com/security/rentalcal-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vacation Rentals
- Booking Platform
- Calendar Sync
- Payments
- Property Management
---
