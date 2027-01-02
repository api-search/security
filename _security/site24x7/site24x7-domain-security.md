---
api_specs:
- filename: site24x7-alarms-api-openapi.yml
  format: yaml
  label: Site24x7 Alarms API
  slug: site24x7-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-alarms-api-openapi.yml
- filename: site24x7-current-status-api-openapi.yml
  format: yaml
  label: Site24x7 Current Status API
  slug: site24x7-current-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-current-status-api-openapi.yml
- filename: site24x7-maintenance-windows-api-openapi.yml
  format: yaml
  label: Site24x7 Maintenance Windows API
  slug: site24x7-maintenance-windows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-maintenance-windows-api-openapi.yml
- filename: site24x7-monitor-groups-api-openapi.yml
  format: yaml
  label: Site24x7 Monitor Groups API
  slug: site24x7-monitor-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-monitor-groups-api-openapi.yml
- filename: site24x7-monitors-api-openapi.yml
  format: yaml
  label: Site24x7 Monitors API
  slug: site24x7-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-monitors-api-openapi.yml
- filename: site24x7-notification-profiles-api-openapi.yml
  format: yaml
  label: Site24x7 Notification Profiles API
  slug: site24x7-notification-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-notification-profiles-api-openapi.yml
- filename: site24x7-outages-api-openapi.yml
  format: yaml
  label: Site24x7 Outages API
  slug: site24x7-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-outages-api-openapi.yml
- filename: site24x7-reports-api-openapi.yml
  format: yaml
  label: Site24x7 Reports API
  slug: site24x7-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-reports-api-openapi.yml
- filename: site24x7-tags-api-openapi.yml
  format: yaml
  label: Site24x7 Tags API
  slug: site24x7-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-tags-api-openapi.yml
- filename: site24x7-threshold-profiles-api-openapi.yml
  format: yaml
  label: Site24x7 Threshold Profiles API
  slug: site24x7-threshold-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-threshold-profiles-api-openapi.yml
- filename: site24x7-users-api-openapi.yml
  format: yaml
  label: Site24x7 Users API
  slug: site24x7-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/site24x7/openapi/site24x7-users-api-openapi.yml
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
  domain: site24x7.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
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
  domain: site24x7.eu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: www.site24x7.com
  hsts: true
  hsts_max_age: 64072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.site24x7.com
  https: false
  https_record:
    present: false
- cert_expires: Jan  4 23:59:59 2027 GMT
  host: www.site24x7.eu
  hsts: true
  hsts_max_age: 64072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Site24x7 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Site24x7, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Site24x7
provider_slug: site24x7
slug: site24x7-domain-security
source_filename: site24x7-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.site24x7.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: api.site24x7.com\n  https_record:\n    present: false\n  https: false\n- host: www.site24x7.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\ndomains:\n- domain: site24x7.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: site24x7.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/site24x7/security/site24x7-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Monitoring
- Observability
- Uptime
- Infrastructure
- Cloud
- APM
- SLA
- Alerts
- Synthetic Monitoring
- Real User Monitoring
- Network Monitoring
- Server Monitoring
- Website Monitoring
- On-Call
- Status Pages
---
