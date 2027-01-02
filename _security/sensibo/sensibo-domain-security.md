---
api_specs:
- filename: sensibo-ac-states-api-openapi.yml
  format: yaml
  label: Sensibo AC States API
  slug: sensibo-ac-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensibo/openapi/sensibo-ac-states-api-openapi.yml
- filename: sensibo-climate-react-api-openapi.yml
  format: yaml
  label: Sensibo Climate React API
  slug: sensibo-climate-react-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensibo/openapi/sensibo-climate-react-api-openapi.yml
- filename: sensibo-devices-api-openapi.yml
  format: yaml
  label: Sensibo Devices API
  slug: sensibo-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensibo/openapi/sensibo-devices-api-openapi.yml
- filename: sensibo-historical-data-api-openapi.yml
  format: yaml
  label: Sensibo Historical Data API
  slug: sensibo-historical-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensibo/openapi/sensibo-historical-data-api-openapi.yml
- filename: sensibo-measurements-api-openapi.yml
  format: yaml
  label: Sensibo Measurements API
  slug: sensibo-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensibo/openapi/sensibo-measurements-api-openapi.yml
- filename: sensibo-schedules-api-openapi.yml
  format: yaml
  label: Sensibo Schedules API
  slug: sensibo-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensibo/openapi/sensibo-schedules-api-openapi.yml
- filename: sensibo-timers-api-openapi.yml
  format: yaml
  label: Sensibo Timers API
  slug: sensibo-timers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensibo/openapi/sensibo-timers-api-openapi.yml
- filename: sensibo-users-api-openapi.yml
  format: yaml
  label: Sensibo Users API
  slug: sensibo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensibo/openapi/sensibo-users-api-openapi.yml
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
  domain: sensibo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 21 22:57:54 2027 GMT
  host: sensibo.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 12:29:47 2027 GMT
  host: support.sensibo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: home.sensibo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sensibo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sensibo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sensibo
provider_slug: sensibo
slug: sensibo-domain-security
source_filename: sensibo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sensibo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:57:54 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: support.sensibo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 12:29:47 2027 GMT\n  hsts: false\n- host: home.sensibo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sensibo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sensibo/security/sensibo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Smart Home
- IoT
- Air Conditioning
- HVAC
- Air Quality
- Climate Control
- Connected Devices
---
