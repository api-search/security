---
api_specs:
- filename: eight-sleep-alarms-api-openapi.yml
  format: yaml
  label: Eight Sleep Alarms API
  slug: eight-sleep-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eight-sleep/openapi/eight-sleep-alarms-api-openapi.yml
- filename: eight-sleep-authentication-api-openapi.yml
  format: yaml
  label: Eight Sleep Authentication API
  slug: eight-sleep-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eight-sleep/openapi/eight-sleep-authentication-api-openapi.yml
- filename: eight-sleep-base-api-openapi.yml
  format: yaml
  label: Eight Sleep Base API
  slug: eight-sleep-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eight-sleep/openapi/eight-sleep-base-api-openapi.yml
- filename: eight-sleep-device-api-openapi.yml
  format: yaml
  label: Eight Sleep Device API
  slug: eight-sleep-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eight-sleep/openapi/eight-sleep-device-api-openapi.yml
- filename: eight-sleep-temperature-api-openapi.yml
  format: yaml
  label: Eight Sleep Temperature API
  slug: eight-sleep-temperature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eight-sleep/openapi/eight-sleep-temperature-api-openapi.yml
- filename: eight-sleep-trends-api-openapi.yml
  format: yaml
  label: Eight Sleep Trends API
  slug: eight-sleep-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eight-sleep/openapi/eight-sleep-trends-api-openapi.yml
- filename: eight-sleep-user-api-openapi.yml
  format: yaml
  label: Eight Sleep User API
  slug: eight-sleep-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eight-sleep/openapi/eight-sleep-user-api-openapi.yml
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
  domain: eightsleep.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 8slp.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 19 04:18:41 2027 GMT
  host: www.eightsleep.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: auth-api.8slp.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: client-api.8slp.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Eight Sleep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eight Sleep, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Eight Sleep
provider_slug: eight-sleep
slug: eight-sleep-domain-security
source_filename: eight-sleep-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eightsleep.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 04:18:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: auth-api.8slp.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\n- host: client-api.8slp.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: eightsleep.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: 8slp.net\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eight-sleep/security/eight-sleep-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sleep
- IoT
- Smart Home
- Wearables
- Health
- Unofficial
---
