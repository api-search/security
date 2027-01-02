---
api_specs:
- filename: weavix-channels-messaging-api-openapi.yml
  format: yaml
  label: Weavix Channels & Messaging API
  slug: weavix-channels-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavix/openapi/weavix-channels-messaging-api-openapi.yml
- filename: weavix-crafts-api-openapi.yml
  format: yaml
  label: Weavix Crafts API
  slug: weavix-crafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavix/openapi/weavix-crafts-api-openapi.yml
- filename: weavix-forms-api-openapi.yml
  format: yaml
  label: Weavix Forms API
  slug: weavix-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavix/openapi/weavix-forms-api-openapi.yml
- filename: weavix-geofences-api-openapi.yml
  format: yaml
  label: Weavix Geofences API
  slug: weavix-geofences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavix/openapi/weavix-geofences-api-openapi.yml
- filename: weavix-mass-alerts-api-openapi.yml
  format: yaml
  label: Weavix Mass Alerts API
  slug: weavix-mass-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavix/openapi/weavix-mass-alerts-api-openapi.yml
- filename: weavix-permission-groups-api-openapi.yml
  format: yaml
  label: Weavix Permission Groups API
  slug: weavix-permission-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavix/openapi/weavix-permission-groups-api-openapi.yml
- filename: weavix-sites-api-openapi.yml
  format: yaml
  label: Weavix Sites API
  slug: weavix-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavix/openapi/weavix-sites-api-openapi.yml
- filename: weavix-user-management-api-openapi.yml
  format: yaml
  label: Weavix User Management API
  slug: weavix-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavix/openapi/weavix-user-management-api-openapi.yml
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
  domain: weavix.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 12:36:04 2027 GMT
  host: weavix.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:43:32 2027 GMT
  host: help.weavix.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 20:37:55 2027 GMT
  host: api.weavix.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Weavix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weavix, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Weavix
provider_slug: weavix
slug: weavix-domain-security
source_filename: weavix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weavix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:36:04 2027 GMT\n  hsts: null\n- host: help.weavix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:43:32 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.weavix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 20:37:55 2027 GMT\n  hsts: null\ndomains:\n- domain: weavix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weavix/security/weavix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Communications
- Frontline Workers
- Workforce Management
- Messaging
- Push To Talk
- Industrial
- IoT
- Location Tracking
- Alerts
- Company
---
