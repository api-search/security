---
api_specs:
- filename: itilite-authentication-api-openapi.yml
  format: yaml
  label: Itilite Authentication API
  slug: itilite-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-authentication-api-openapi.yml
- filename: itilite-booking-data-api-openapi.yml
  format: yaml
  label: Itilite Booking Data API
  slug: itilite-booking-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-booking-data-api-openapi.yml
- filename: itilite-itinerary-data-api-openapi.yml
  format: yaml
  label: Itilite Itinerary Data API
  slug: itilite-itinerary-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-itinerary-data-api-openapi.yml
- filename: itilite-user-management-api-openapi.yml
  format: yaml
  label: Itilite User Management API
  slug: itilite-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-user-management-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: itilite.com
  spf: true
hosts:
- cert_expires: Jan 27 00:10:18 2027 GMT
  host: www.itilite.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Itilite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Itilite, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Itilite
provider_slug: itilite
slug: itilite-domain-security
source_filename: itilite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.itilite.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 00:10:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: itilite.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itilite/security/itilite-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- Expenses
- Corporate
- Software-as-a-Service
---
