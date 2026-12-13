---
api_specs:
- filename: vistalink-com-account-api-openapi.yml
  format: yaml
  label: VistaLink Account API
  slug: vistalink-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-account-api-openapi.yml
- filename: vistalink-com-guests-api-openapi.yml
  format: yaml
  label: VistaLink Guests API
  slug: vistalink-com-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-guests-api-openapi.yml
- filename: vistalink-com-hotels-api-openapi.yml
  format: yaml
  label: VistaLink Hotels API
  slug: vistalink-com-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-hotels-api-openapi.yml
- filename: vistalink-com-sessions-api-openapi.yml
  format: yaml
  label: VistaLink Sessions API
  slug: vistalink-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-sessions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vistalink.com
  spf: false
hosts:
- cert_expires: Jan  8 04:21:49 2027 GMT
  host: vistalink.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VistaLink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VistaLink, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: VistaLink
provider_slug: vistalink-com
slug: vistalink-com-domain-security
source_filename: vistalink-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vistalink.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 04:21:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vistalink.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vistalink-com/security/vistalink-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Hospitality
- Travel
- Hotel Search
- Booking
---
