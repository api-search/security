---
api_specs:
- filename: bitfinder-air-data-api-openapi.yml
  format: yaml
  label: Bitfinder Air Data API
  slug: bitfinder-air-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfinder/openapi/bitfinder-air-data-api-openapi.yml
- filename: bitfinder-devices-api-openapi.yml
  format: yaml
  label: Bitfinder Devices API
  slug: bitfinder-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfinder/openapi/bitfinder-devices-api-openapi.yml
- filename: bitfinder-user-api-openapi.yml
  format: yaml
  label: Bitfinder User API
  slug: bitfinder-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfinder/openapi/bitfinder-user-api-openapi.yml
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
  domain: getawair.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: awair.is
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 22:00:36 2027 GMT
  host: getawair.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 20:16:41 2027 GMT
  host: docs.developer.getawair.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 20:22:43 2027 GMT
  host: developer-apis.awair.is
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bitfinder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bitfinder, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bitfinder
provider_slug: bitfinder
slug: bitfinder-domain-security
source_filename: bitfinder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getawair.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 22:00:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.developer.getawair.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:16:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer-apis.awair.is\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 20:22:43 2027 GMT\n  hsts: null\ndomains:\n- domain: getawair.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: awair.is\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitfinder/security/bitfinder-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Air Quality
- IoT
- Environmental Monitoring
- Smart Home
- Sensors
- Health
- Developer API
---
