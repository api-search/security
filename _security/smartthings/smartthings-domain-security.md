---
api_specs:
- filename: smartthings-apps-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Apps API
  slug: smartthings-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-apps-api-openapi.yml
- filename: smartthings-capabilities-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Capabilities API
  slug: smartthings-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-capabilities-api-openapi.yml
- filename: smartthings-device-commands-status-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Device Commands & Status API
  slug: smartthings-device-commands-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-device-commands-status-api-openapi.yml
- filename: smartthings-devices-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Devices API
  slug: smartthings-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-devices-api-openapi.yml
- filename: smartthings-history-api-openapi.yml
  format: yaml
  label: Samsung SmartThings History API
  slug: smartthings-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-history-api-openapi.yml
- filename: smartthings-installed-apps-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Installed Apps API
  slug: smartthings-installed-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-installed-apps-api-openapi.yml
- filename: smartthings-locations-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Locations API
  slug: smartthings-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-locations-api-openapi.yml
- filename: smartthings-presentations-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Presentations API
  slug: smartthings-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-presentations-api-openapi.yml
- filename: smartthings-rooms-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Rooms API
  slug: smartthings-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-rooms-api-openapi.yml
- filename: smartthings-rules-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Rules API
  slug: smartthings-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-rules-api-openapi.yml
- filename: smartthings-scenes-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Scenes API
  slug: smartthings-scenes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-scenes-api-openapi.yml
- filename: smartthings-schedules-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Schedules API
  slug: smartthings-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-schedules-api-openapi.yml
- filename: smartthings-subscriptions-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Subscriptions API
  slug: smartthings-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-subscriptions-api-openapi.yml
- filename: smartthings-virtual-devices-api-openapi.yml
  format: yaml
  label: Samsung SmartThings Virtual Devices API
  slug: smartthings-virtual-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartthings/openapi/smartthings-virtual-devices-api-openapi.yml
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
  domain: smartthings.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - google
  - openai
  - zoom
hosts:
- cert_expires: May  7 23:59:59 2027 GMT
  host: www.smartthings.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: developer.smartthings.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: api.smartthings.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Samsung SmartThings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Samsung SmartThings, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Samsung SmartThings
provider_slug: smartthings
slug: smartthings-domain-security
source_filename: smartthings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smartthings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.smartthings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smartthings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: smartthings.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - google\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartthings/security/smartthings-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Smart Home
- IoT
- Home Automation
- Devices
- Samsung
---
