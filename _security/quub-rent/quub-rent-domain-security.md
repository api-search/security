---
api_specs:
- filename: quub-rent-bookings-api-openapi.yml
  format: yaml
  label: Quub Bookings API
  slug: quub-rent-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-bookings-api-openapi.yml
- filename: quub-rent-guides-api-openapi.yml
  format: yaml
  label: Quub Guides API
  slug: quub-rent-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-guides-api-openapi.yml
- filename: quub-rent-hotels-api-openapi.yml
  format: yaml
  label: Quub Hotels API
  slug: quub-rent-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-hotels-api-openapi.yml
- filename: quub-rent-keys-api-openapi.yml
  format: yaml
  label: Quub Keys API
  slug: quub-rent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-keys-api-openapi.yml
- filename: quub-rent-status-api-openapi.yml
  format: yaml
  label: Quub Status API
  slug: quub-rent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-status-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: quub.rent
  spf: true
hosts:
- cert_expires: Feb 19 19:39:37 2027 GMT
  host: quub.rent
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quub
provider_slug: quub-rent
slug: quub-rent-domain-security
source_filename: quub-rent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quub.rent\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 19:39:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quub.rent\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quub-rent/security/quub-rent-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hospitality
- Travel
- Booking
- Hotels
- Apartments
---
