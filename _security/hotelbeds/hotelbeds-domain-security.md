---
api_specs:
- filename: hotelbeds-activities-api-openapi.yml
  format: yaml
  label: Hotelbeds Activities API
  slug: hotelbeds-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-activities-api-openapi.yml
- filename: hotelbeds-booking-api-openapi.yml
  format: yaml
  label: Hotelbeds Booking API
  slug: hotelbeds-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-booking-api-openapi.yml
- filename: hotelbeds-cache-api-openapi.yml
  format: yaml
  label: Hotelbeds Cache API
  slug: hotelbeds-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-cache-api-openapi.yml
- filename: hotelbeds-content-api-openapi.yml
  format: yaml
  label: Hotelbeds Content API
  slug: hotelbeds-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-content-api-openapi.yml
- filename: hotelbeds-transfers-api-openapi.yml
  format: yaml
  label: Hotelbeds Transfers API
  slug: hotelbeds-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-transfers-api-openapi.yml
- filename: hotelbeds-activities-portfolio-api-openapi.yml
  format: yaml
  label: Hotelbeds Activities portfolio API
  slug: hotelbeds-activities-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelbeds/openapi/hotelbeds-activities-portfolio-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: hotelbeds.com
  spf: true
hosts:
- cert_expires: Feb 24 09:09:34 2027 GMT
  host: discover.hotelbeds.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: developer.hotelbeds.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 22 15:13:26 2027 GMT
  host: api.hotelbeds.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hotelbeds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hotelbeds, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hotelbeds
provider_slug: hotelbeds
slug: hotelbeds-domain-security
source_filename: hotelbeds-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: discover.hotelbeds.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 09:09:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.hotelbeds.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: false\n- host: api.hotelbeds.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 15:13:26 2027 GMT\n  hsts: null\ndomains:\n- domain: hotelbeds.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hotelbeds/security/hotelbeds-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Hotels
- Bedbank
- Accommodation
- Booking
---
