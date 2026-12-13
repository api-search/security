---
api_specs:
- filename: threshold-rentals-bookings-api-openapi.yml
  format: yaml
  label: Threshold Rentals Bookings API
  slug: threshold-rentals-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threshold-rentals/openapi/threshold-rentals-bookings-api-openapi.yml
- filename: threshold-rentals-quotes-api-openapi.yml
  format: yaml
  label: Threshold Rentals Quotes API
  slug: threshold-rentals-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threshold-rentals/openapi/threshold-rentals-quotes-api-openapi.yml
- filename: threshold-rentals-search-api-openapi.yml
  format: yaml
  label: Threshold Rentals Search API
  slug: threshold-rentals-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threshold-rentals/openapi/threshold-rentals-search-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: threshold.rentals
  spf: false
hosts:
- cert_expires: Jan 25 05:28:34 2027 GMT
  host: threshold.rentals
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Threshold Rentals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Threshold Rentals, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Threshold Rentals
provider_slug: threshold-rentals
slug: threshold-rentals-domain-security
source_filename: threshold-rentals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: threshold.rentals\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 05:28:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: threshold.rentals\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/threshold-rentals/security/threshold-rentals-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vacation Rentals
- AI Assistant
- Direct Booking
- Host Tools
- Independent Hosts
---
