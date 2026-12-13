---
api_specs:
- filename: govee-device-control-api-openapi.yml
  format: yaml
  label: Govee Device Control API
  slug: govee-device-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govee/openapi/govee-device-control-api-openapi.yml
- filename: govee-device-state-api-openapi.yml
  format: yaml
  label: Govee Device State API
  slug: govee-device-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govee/openapi/govee-device-state-api-openapi.yml
- filename: govee-devices-api-openapi.yml
  format: yaml
  label: Govee Devices API
  slug: govee-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govee/openapi/govee-devices-api-openapi.yml
- filename: govee-scenes-api-openapi.yml
  format: yaml
  label: Govee Scenes API
  slug: govee-scenes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govee/openapi/govee-scenes-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: govee.com
  spf: true
hosts:
- cert_expires: Jan 25 20:50:01 2027 GMT
  host: us.govee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 19 10:17:30 2027 GMT
  host: developer.govee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: openapi.api.govee.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Govee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Govee, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Govee
provider_slug: govee
slug: govee-domain-security
source_filename: govee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: us.govee.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:50:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.govee.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 10:17:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: openapi.api.govee.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: govee.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/govee/security/govee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Smart Home
- Smart Lighting
- IoT
- LED
- Home Automation
- Device Control
---
