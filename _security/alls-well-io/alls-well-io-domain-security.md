---
api_specs:
- filename: alls-well-io-badges-api-openapi.yml
  format: yaml
  label: All's Well Badges API
  slug: alls-well-io-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-badges-api-openapi.yml
- filename: alls-well-io-checks-api-openapi.yml
  format: yaml
  label: All's Well Checks API
  slug: alls-well-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-checks-api-openapi.yml
- filename: alls-well-io-heartbeats-api-openapi.yml
  format: yaml
  label: All's Well Heartbeats API
  slug: alls-well-io-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-heartbeats-api-openapi.yml
- filename: alls-well-io-incidents-api-openapi.yml
  format: yaml
  label: All's Well Incidents API
  slug: alls-well-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-incidents-api-openapi.yml
- filename: alls-well-io-monitors-api-openapi.yml
  format: yaml
  label: All's Well Monitors API
  slug: alls-well-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-monitors-api-openapi.yml
- filename: alls-well-io-notification-contacts-api-openapi.yml
  format: yaml
  label: All's Well Notification contacts API
  slug: alls-well-io-notification-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-notification-contacts-api-openapi.yml
- filename: alls-well-io-projects-api-openapi.yml
  format: yaml
  label: All's Well Projects API
  slug: alls-well-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-projects-api-openapi.yml
- filename: alls-well-io-teams-api-openapi.yml
  format: yaml
  label: All's Well Teams API
  slug: alls-well-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alls-well.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Mar 10 13:58:08 2027 GMT
  host: alls-well.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: All's Well Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for All''s Well, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: All's Well
provider_slug: alls-well-io
slug: alls-well-io-domain-security
source_filename: alls-well-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alls-well.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 13:58:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: alls-well.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alls-well-io/security/alls-well-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Uptime Monitoring
- Status Pages
- Incident Management
- Heartbeat Monitoring
- SSL Monitoring
- Observability
- MCP
- Alerting
---
