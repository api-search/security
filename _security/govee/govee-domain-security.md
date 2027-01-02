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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: govee.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 20:50:01 2027 GMT
  host: us.govee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 10:17:30 2027 GMT
  host: developer.govee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: openapi.api.govee.com
  hsts: null
  https: true
  https_record:
    present: false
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
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: us.govee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:50:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.govee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 10:17:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: openapi.api.govee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: govee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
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
