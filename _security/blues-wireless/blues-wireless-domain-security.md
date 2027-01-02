---
api_specs:
- filename: blues-wireless-alert-api-openapi.yml
  format: yaml
  label: Blues Alert API
  slug: blues-wireless-alert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-alert-api-openapi.yml
- filename: blues-wireless-authorization-api-openapi.yml
  format: yaml
  label: Blues Authorization API
  slug: blues-wireless-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-authorization-api-openapi.yml
- filename: blues-wireless-billing-account-api-openapi.yml
  format: yaml
  label: Blues Billing Account API
  slug: blues-wireless-billing-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-billing-account-api-openapi.yml
- filename: blues-wireless-device-api-openapi.yml
  format: yaml
  label: Blues Device API
  slug: blues-wireless-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-device-api-openapi.yml
- filename: blues-wireless-event-api-openapi.yml
  format: yaml
  label: Blues Event API
  slug: blues-wireless-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-event-api-openapi.yml
- filename: blues-wireless-external-devices-api-openapi.yml
  format: yaml
  label: Blues external devices API
  slug: blues-wireless-external-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-external-devices-api-openapi.yml
- filename: blues-wireless-jobs-api-openapi.yml
  format: yaml
  label: Blues Jobs API
  slug: blues-wireless-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-jobs-api-openapi.yml
- filename: blues-wireless-monitor-api-openapi.yml
  format: yaml
  label: Blues Monitor API
  slug: blues-wireless-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-monitor-api-openapi.yml
- filename: blues-wireless-organization-api-openapi.yml
  format: yaml
  label: Blues Organization API
  slug: blues-wireless-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-organization-api-openapi.yml
- filename: blues-wireless-project-api-openapi.yml
  format: yaml
  label: Blues Project API
  slug: blues-wireless-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-project-api-openapi.yml
- filename: blues-wireless-route-api-openapi.yml
  format: yaml
  label: Blues Route API
  slug: blues-wireless-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-route-api-openapi.yml
- filename: blues-wireless-usage-api-openapi.yml
  format: yaml
  label: Blues Usage API
  slug: blues-wireless-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-usage-api-openapi.yml
- filename: blues-wireless-webhook-api-openapi.yml
  format: yaml
  label: Blues Webhook API
  slug: blues-wireless-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blues-wireless/openapi/blues-wireless-webhook-api-openapi.yml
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
  domain: blues.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blues.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
hosts:
- cert_expires: Feb 13 04:04:55 2027 GMT
  host: blues.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: dev.blues.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 02:15:42 2027 GMT
  host: api.notefile.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blues Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blues, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Blues
provider_slug: blues-wireless
slug: blues-wireless-domain-security
source_filename: blues-wireless-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blues.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:04:55 2027 GMT\n  hsts: false\n- host: dev.blues.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: false\n- host: api.notefile.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 02:15:42 2027 GMT\n  hsts: null\ndomains:\n- domain: blues.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: blues.io\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blues-wireless/security/blues-wireless-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- IoT
- Cellular
- Connectivity
- Device Management
- Fleet Management
- Satellite
- LoRA
- Wi-Fi
- Notecard
- Notehub
---
