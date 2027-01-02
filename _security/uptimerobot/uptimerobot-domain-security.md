---
api_specs:
- filename: uptimerobot-alert-contacts-api-openapi.yml
  format: yaml
  label: UptimeRobot Alert Contacts API
  slug: uptimerobot-alert-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-alert-contacts-api-openapi.yml
- filename: uptimerobot-incidents-api-openapi.yml
  format: yaml
  label: UptimeRobot Incidents API
  slug: uptimerobot-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-incidents-api-openapi.yml
- filename: uptimerobot-integrations-api-openapi.yml
  format: yaml
  label: UptimeRobot Integrations API
  slug: uptimerobot-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-integrations-api-openapi.yml
- filename: uptimerobot-maintenance-windows-api-openapi.yml
  format: yaml
  label: UptimeRobot Maintenance Windows API
  slug: uptimerobot-maintenance-windows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-maintenance-windows-api-openapi.yml
- filename: uptimerobot-monitor-groups-api-openapi.yml
  format: yaml
  label: UptimeRobot Monitor Groups API
  slug: uptimerobot-monitor-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-monitor-groups-api-openapi.yml
- filename: uptimerobot-monitors-api-openapi.yml
  format: yaml
  label: UptimeRobot Monitors API
  slug: uptimerobot-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-monitors-api-openapi.yml
- filename: uptimerobot-monitors-bulk-operations-api-openapi.yml
  format: yaml
  label: UptimeRobot Monitors - Bulk Operations API
  slug: uptimerobot-monitors-bulk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-monitors-bulk-operations-api-openapi.yml
- filename: uptimerobot-psp-announcements-api-openapi.yml
  format: yaml
  label: UptimeRobot PSP Announcements API
  slug: uptimerobot-psp-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-psp-announcements-api-openapi.yml
- filename: uptimerobot-public-status-pages-api-openapi.yml
  format: yaml
  label: UptimeRobot Public Status Pages API
  slug: uptimerobot-public-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-public-status-pages-api-openapi.yml
- filename: uptimerobot-storm-protection-api-openapi.yml
  format: yaml
  label: UptimeRobot Storm Protection API
  slug: uptimerobot-storm-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-storm-protection-api-openapi.yml
- filename: uptimerobot-tags-api-openapi.yml
  format: yaml
  label: UptimeRobot Tags API
  slug: uptimerobot-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-tags-api-openapi.yml
- filename: uptimerobot-user-api-openapi.yml
  format: yaml
  label: UptimeRobot User API
  slug: uptimerobot-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimerobot/openapi/uptimerobot-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: uptimerobot.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb  8 15:35:48 2027 GMT
  host: uptimerobot.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  8 11:25:14 2027 GMT
  host: api.uptimerobot.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: UptimeRobot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UptimeRobot, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: UptimeRobot
provider_slug: uptimerobot
slug: uptimerobot-domain-security
source_filename: uptimerobot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uptimerobot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:35:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.uptimerobot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:25:14 2027 GMT\n  hsts: null\ndomains:\n- domain: uptimerobot.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uptimerobot/security/uptimerobot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Uptime Monitoring
- Status Pages
- Incident Management
- DevOps
- Monitoring Integrations
---
