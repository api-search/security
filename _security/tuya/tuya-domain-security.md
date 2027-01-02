---
api_specs:
- filename: tuya-device-control-api-openapi.yml
  format: yaml
  label: Tuya Device Control API
  slug: tuya-device-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuya/openapi/tuya-device-control-api-openapi.yml
- filename: tuya-device-logs-api-openapi.yml
  format: yaml
  label: Tuya Device Logs API
  slug: tuya-device-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuya/openapi/tuya-device-logs-api-openapi.yml
- filename: tuya-device-users-api-openapi.yml
  format: yaml
  label: Tuya Device Users API
  slug: tuya-device-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuya/openapi/tuya-device-users-api-openapi.yml
- filename: tuya-devices-api-openapi.yml
  format: yaml
  label: Tuya Devices API
  slug: tuya-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuya/openapi/tuya-devices-api-openapi.yml
- filename: tuya-sub-devices-api-openapi.yml
  format: yaml
  label: Tuya Sub Devices API
  slug: tuya-sub-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuya/openapi/tuya-sub-devices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tuya.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tuyaus.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 12:08:10 2027 GMT
  host: developer.tuya.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 12:08:10 2027 GMT
  host: iot.tuya.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: openapi.tuyaus.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tuya Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tuya, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tuya
provider_slug: tuya
slug: tuya-domain-security
source_filename: tuya-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.tuya.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:08:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: iot.tuya.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:08:10 2027 GMT\n  hsts: null\n- host: openapi.tuyaus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tuya.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: tuyaus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tuya/security/tuya-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IoT
- Smart Home
- Devices
- Cloud Platform
- Automation
- Industrial IoT
- Device Management
---
