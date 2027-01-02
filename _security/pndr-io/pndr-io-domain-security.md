---
api_specs:
- filename: pndr-io-activity-api-openapi.yml
  format: yaml
  label: Pndr Activity API
  slug: pndr-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-activity-api-openapi.yml
- filename: pndr-io-attachments-api-openapi.yml
  format: yaml
  label: Pndr Attachments API
  slug: pndr-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-attachments-api-openapi.yml
- filename: pndr-io-bots-api-openapi.yml
  format: yaml
  label: Pndr Bots API
  slug: pndr-io-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-bots-api-openapi.yml
- filename: pndr-io-calendar-api-openapi.yml
  format: yaml
  label: Pndr Calendar API
  slug: pndr-io-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-calendar-api-openapi.yml
- filename: pndr-io-checklist-api-openapi.yml
  format: yaml
  label: Pndr Checklist API
  slug: pndr-io-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-checklist-api-openapi.yml
- filename: pndr-io-comments-api-openapi.yml
  format: yaml
  label: Pndr Comments API
  slug: pndr-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-comments-api-openapi.yml
- filename: pndr-io-dashboard-api-openapi.yml
  format: yaml
  label: Pndr Dashboard API
  slug: pndr-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-dashboard-api-openapi.yml
- filename: pndr-io-habits-api-openapi.yml
  format: yaml
  label: Pndr Habits API
  slug: pndr-io-habits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-habits-api-openapi.yml
- filename: pndr-io-ideas-api-openapi.yml
  format: yaml
  label: Pndr Ideas API
  slug: pndr-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-ideas-api-openapi.yml
- filename: pndr-io-logs-api-openapi.yml
  format: yaml
  label: Pndr Logs API
  slug: pndr-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-logs-api-openapi.yml
- filename: pndr-io-packages-api-openapi.yml
  format: yaml
  label: Pndr Packages API
  slug: pndr-io-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-packages-api-openapi.yml
- filename: pndr-io-search-api-openapi.yml
  format: yaml
  label: Pndr Search API
  slug: pndr-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-search-api-openapi.yml
- filename: pndr-io-settings-api-openapi.yml
  format: yaml
  label: Pndr Settings API
  slug: pndr-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-settings-api-openapi.yml
- filename: pndr-io-sports-api-openapi.yml
  format: yaml
  label: Pndr Sports API
  slug: pndr-io-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-sports-api-openapi.yml
- filename: pndr-io-tags-api-openapi.yml
  format: yaml
  label: Pndr Tags API
  slug: pndr-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-tags-api-openapi.yml
- filename: pndr-io-thoughts-api-openapi.yml
  format: yaml
  label: Pndr Thoughts API
  slug: pndr-io-thoughts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-thoughts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pndr.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 22:03:24 2027 GMT
  host: pndr.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pndr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pndr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pndr
provider_slug: pndr-io
slug: pndr-io-domain-security
source_filename: pndr-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pndr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:03:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pndr.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pndr-io/security/pndr-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Productivity
- Task Management
- Habit Tracking
- Journaling
- MCP
- Personal Information Management
- Calendar
---
