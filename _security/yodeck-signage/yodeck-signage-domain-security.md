---
api_specs:
- filename: yodeck-signage-layouts-api-openapi.yml
  format: yaml
  label: Yodeck Layouts API
  slug: yodeck-signage-layouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yodeck-signage/openapi/yodeck-signage-layouts-api-openapi.yml
- filename: yodeck-signage-media-api-openapi.yml
  format: yaml
  label: Yodeck Media API
  slug: yodeck-signage-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yodeck-signage/openapi/yodeck-signage-media-api-openapi.yml
- filename: yodeck-signage-playlists-api-openapi.yml
  format: yaml
  label: Yodeck Playlists API
  slug: yodeck-signage-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yodeck-signage/openapi/yodeck-signage-playlists-api-openapi.yml
- filename: yodeck-signage-schedules-api-openapi.yml
  format: yaml
  label: Yodeck Schedules API
  slug: yodeck-signage-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yodeck-signage/openapi/yodeck-signage-schedules-api-openapi.yml
- filename: yodeck-signage-screens-api-openapi.yml
  format: yaml
  label: Yodeck Screens API
  slug: yodeck-signage-screens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yodeck-signage/openapi/yodeck-signage-screens-api-openapi.yml
- filename: yodeck-signage-shows-api-openapi.yml
  format: yaml
  label: Yodeck Shows API
  slug: yodeck-signage-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yodeck-signage/openapi/yodeck-signage-shows-api-openapi.yml
- filename: yodeck-signage-workspaces-api-openapi.yml
  format: yaml
  label: Yodeck Workspaces API
  slug: yodeck-signage-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yodeck-signage/openapi/yodeck-signage-workspaces-api-openapi.yml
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
  domain: yodeck.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jun 19 23:59:59 2027 GMT
  host: www.yodeck.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 19 23:59:59 2027 GMT
  host: app.yodeck.com
  hsts: true
  hsts_max_age: 16000000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Yodeck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yodeck, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Yodeck
provider_slug: yodeck-signage
slug: yodeck-signage-domain-security
source_filename: yodeck-signage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.yodeck.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.yodeck.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\ndomains:\n- domain: yodeck.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yodeck-signage/security/yodeck-signage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Signage
- Screen Management
- Content Management
- Media
- Playlists
- Scheduling
- Raspberry Pi
---
