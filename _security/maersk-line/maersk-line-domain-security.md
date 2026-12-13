---
api_specs:
- filename: maersk-line-airbookings-api-openapi.yml
  format: yaml
  label: Maersk AirBookings API
  slug: maersk-line-airbookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maersk-line/openapi/maersk-line-airbookings-api-openapi.yml
- filename: maersk-line-bookings-api-openapi.yml
  format: yaml
  label: Maersk Bookings API
  slug: maersk-line-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maersk-line/openapi/maersk-line-bookings-api-openapi.yml
- filename: maersk-line-containers-api-openapi.yml
  format: yaml
  label: Maersk Containers API
  slug: maersk-line-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maersk-line/openapi/maersk-line-containers-api-openapi.yml
- filename: maersk-line-demurragedetention-api-openapi.yml
  format: yaml
  label: Maersk DemurrageDetention API
  slug: maersk-line-demurragedetention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maersk-line/openapi/maersk-line-demurragedetention-api-openapi.yml
- filename: maersk-line-locations-api-openapi.yml
  format: yaml
  label: Maersk Locations API
  slug: maersk-line-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maersk-line/openapi/maersk-line-locations-api-openapi.yml
- filename: maersk-line-offers-api-openapi.yml
  format: yaml
  label: Maersk Offers API
  slug: maersk-line-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maersk-line/openapi/maersk-line-offers-api-openapi.yml
- filename: maersk-line-schedules-api-openapi.yml
  format: yaml
  label: Maersk Schedules API
  slug: maersk-line-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maersk-line/openapi/maersk-line-schedules-api-openapi.yml
- filename: maersk-line-tracking-api-openapi.yml
  format: yaml
  label: Maersk Tracking API
  slug: maersk-line-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maersk-line/openapi/maersk-line-tracking-api-openapi.yml
- filename: maersk-line-vgm-api-openapi.yml
  format: yaml
  label: Maersk VGM API
  slug: maersk-line-vgm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maersk-line/openapi/maersk-line-vgm-api-openapi.yml
- filename: maersk-line-bill-of-lading-api-openapi.yml
  format: yaml
  label: Maersk Bill of Lading API
  slug: maersk-line-bill-of-lading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maersk-line/openapi/maersk-line-bill-of-lading-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuemail "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: maersk.com
  spf: true
hosts:
- cert_expires: Jan  7 01:50:38 2027 GMT
  host: www.maersk.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  7 01:54:28 2027 GMT
  host: developer.maersk.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 26 23:53:07 2027 GMT
  host: api.maersk.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Maersk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maersk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Maersk
provider_slug: maersk-line
slug: maersk-line-domain-security
source_filename: maersk-line-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.maersk.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 01:50:38 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: developer.maersk.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 01:54:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.maersk.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:53:07 2027 GMT\n  hsts: null\ndomains:\n- domain: maersk.com\n  dnssec: false\n  caa:\n  - 0 issuemail \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maersk-line/security/maersk-line-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Shipping
- Logistics
- Container Shipping
- Ocean Freight
- Air Freight
- Supply Chain
- DCSA
- Maritime
- Freight
---
