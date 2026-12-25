---
api_specs:
- filename: hyperping-io-incidents-api-openapi.yml
  format: yaml
  label: Hyperping Incidents API
  slug: hyperping-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-incidents-api-openapi.yml
- filename: hyperping-io-maintenance-api-openapi.yml
  format: yaml
  label: Hyperping Maintenance API
  slug: hyperping-io-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-maintenance-api-openapi.yml
- filename: hyperping-io-monitor-groups-api-openapi.yml
  format: yaml
  label: Hyperping Monitor groups API
  slug: hyperping-io-monitor-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-monitor-groups-api-openapi.yml
- filename: hyperping-io-monitors-api-openapi.yml
  format: yaml
  label: Hyperping Monitors API
  slug: hyperping-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-monitors-api-openapi.yml
- filename: hyperping-io-outages-api-openapi.yml
  format: yaml
  label: Hyperping Outages API
  slug: hyperping-io-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-outages-api-openapi.yml
- filename: hyperping-io-reports-api-openapi.yml
  format: yaml
  label: Hyperping Reports API
  slug: hyperping-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-reports-api-openapi.yml
- filename: hyperping-io-sso-connections-api-openapi.yml
  format: yaml
  label: Hyperping SSO connections API
  slug: hyperping-io-sso-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-sso-connections-api-openapi.yml
- filename: hyperping-io-status-pages-api-openapi.yml
  format: yaml
  label: Hyperping Status pages API
  slug: hyperping-io-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-status-pages-api-openapi.yml
- filename: hyperping-io-health-checks-api-openapi.yml
  format: yaml
  label: Hyperping Health Checks API
  slug: hyperping-io-health-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperping-io/openapi/hyperping-io-health-checks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hyperping.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 23:21:36 2027 GMT
  host: hyperping.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hyperping Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hyperping, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hyperping
provider_slug: hyperping-io
slug: hyperping-io-domain-security
source_filename: hyperping-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hyperping.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:21:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hyperping.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperping-io/security/hyperping-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Uptime Monitoring
- Status Pages
- Incident Management
- On-Call
- API Monitoring
- Observability
- MCP
---
