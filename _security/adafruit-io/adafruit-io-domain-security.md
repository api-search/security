---
api_specs:
- filename: adafruit-io-activities-api-openapi.yml
  format: yaml
  label: Adafruit IO Activities API
  slug: adafruit-io-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-activities-api-openapi.yml
- filename: adafruit-io-blocks-api-openapi.yml
  format: yaml
  label: Adafruit IO Blocks API
  slug: adafruit-io-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-blocks-api-openapi.yml
- filename: adafruit-io-dashboards-api-openapi.yml
  format: yaml
  label: Adafruit IO Dashboards API
  slug: adafruit-io-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-dashboards-api-openapi.yml
- filename: adafruit-io-data-api-openapi.yml
  format: yaml
  label: Adafruit IO Data API
  slug: adafruit-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-data-api-openapi.yml
- filename: adafruit-io-feeds-api-openapi.yml
  format: yaml
  label: Adafruit IO Feeds API
  slug: adafruit-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-feeds-api-openapi.yml
- filename: adafruit-io-groups-api-openapi.yml
  format: yaml
  label: Adafruit IO Groups API
  slug: adafruit-io-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-groups-api-openapi.yml
- filename: adafruit-io-permissions-api-openapi.yml
  format: yaml
  label: Adafruit IO Permissions API
  slug: adafruit-io-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-permissions-api-openapi.yml
- filename: adafruit-io-tokens-api-openapi.yml
  format: yaml
  label: Adafruit IO Tokens API
  slug: adafruit-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-tokens-api-openapi.yml
- filename: adafruit-io-triggers-api-openapi.yml
  format: yaml
  label: Adafruit IO Triggers API
  slug: adafruit-io-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-triggers-api-openapi.yml
- filename: adafruit-io-users-api-openapi.yml
  format: yaml
  label: Adafruit IO Users API
  slug: adafruit-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-users-api-openapi.yml
- filename: adafruit-io-webhooks-api-openapi.yml
  format: yaml
  label: Adafruit IO Webhooks API
  slug: adafruit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adafruit-io/openapi/adafruit-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: adafruit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: www.adafruit.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: io.adafruit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Adafruit IO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adafruit IO, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Adafruit IO
provider_slug: adafruit-io
slug: adafruit-io-domain-security
source_filename: adafruit-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adafruit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: io.adafruit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: adafruit.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adafruit-io/security/adafruit-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- IoT
- MQTT
- Maker
- Hobbyist
- Circuit Python
- Arduino
- ESP32
- Feather
- Dashboards
- Time Series
---
