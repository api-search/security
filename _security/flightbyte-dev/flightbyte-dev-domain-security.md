---
api_specs:
- filename: flightbyte-dev-countries-api-openapi.yml
  format: yaml
  label: FlightByte Countries API
  slug: flightbyte-dev-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightbyte-dev/openapi/flightbyte-dev-countries-api-openapi.yml
- filename: flightbyte-dev-flights-api-openapi.yml
  format: yaml
  label: FlightByte Flights API
  slug: flightbyte-dev-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightbyte-dev/openapi/flightbyte-dev-flights-api-openapi.yml
- filename: flightbyte-dev-subscriptions-api-openapi.yml
  format: yaml
  label: FlightByte Subscriptions API
  slug: flightbyte-dev-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightbyte-dev/openapi/flightbyte-dev-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flightbyte.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb  6 21:15:45 2027 GMT
  host: flightbyte.dev
  hsts: true
  hsts_max_age: 63072000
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
name: FlightByte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlightByte, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FlightByte
provider_slug: flightbyte-dev
slug: flightbyte-dev-domain-security
source_filename: flightbyte-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flightbyte.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 21:15:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flightbyte.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flightbyte-dev/security/flightbyte-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Flights
- Webhook
- Aviation
---
