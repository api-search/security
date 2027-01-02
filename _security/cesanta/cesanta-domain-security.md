---
api_specs:
- filename: cesanta-data-api-openapi.yml
  format: yaml
  label: Cesanta Data API
  slug: cesanta-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesanta/openapi/cesanta-data-api-openapi.yml
- filename: cesanta-devices-api-openapi.yml
  format: yaml
  label: Cesanta Devices API
  slug: cesanta-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesanta/openapi/cesanta-devices-api-openapi.yml
- filename: cesanta-keys-api-openapi.yml
  format: yaml
  label: Cesanta Keys API
  slug: cesanta-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesanta/openapi/cesanta-keys-api-openapi.yml
- filename: cesanta-logs-api-openapi.yml
  format: yaml
  label: Cesanta Logs API
  slug: cesanta-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cesanta/openapi/cesanta-logs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cesanta.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mdash.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 19 12:50:26 2027 GMT
  host: cesanta.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 08:11:03 2027 GMT
  host: mdash.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 08:11:03 2027 GMT
  host: dash.mongoose-os.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cesanta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cesanta, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cesanta
provider_slug: cesanta
slug: cesanta-domain-security
source_filename: cesanta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cesanta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 12:50:26 2027 GMT\n  hsts: false\n- host: mdash.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:11:03 2027 GMT\n  hsts: null\n- host: dash.mongoose-os.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:11:03 2027 GMT\n  hsts: null\ndomains:\n- domain: cesanta.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mdash.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n\
  \  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cesanta/security/cesanta-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- IoT
- Embedded
- Device Management
- Firmware
- OTA
- Networking
- MQTT
---
