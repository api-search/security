---
api_specs:
- filename: tieriv-fms-map-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Map API
  slug: tieriv-fms-map-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-map-api-api-openapi.yml
- filename: tieriv-fms-project-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Project API
  slug: tieriv-fms-project-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-project-api-api-openapi.yml
- filename: tieriv-fms-schedule-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Schedule API
  slug: tieriv-fms-schedule-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-schedule-api-api-openapi.yml
- filename: tieriv-fms-vehicle-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Vehicle API
  slug: tieriv-fms-vehicle-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-vehicle-api-api-openapi.yml
- filename: tieriv-fms-websocket-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS WebSocket API
  slug: tieriv-fms-websocket-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-websocket-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tier4.co.jp
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Feb  9 11:00:14 2027 GMT
  host: tier4.co.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TIER IV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TIER IV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TIER IV
provider_slug: tieriv
slug: tieriv-domain-security
source_filename: tieriv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tier4.co.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:00:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tier4.co.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tieriv/security/tieriv-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Autonomous Driving
- Automotive
- Mobility
- Open Source
- Autoware
- Robotics
- Japan
---
