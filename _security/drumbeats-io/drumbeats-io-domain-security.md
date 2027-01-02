---
api_specs:
- filename: drumbeats-io-incidents-api-openapi.yml
  format: yaml
  label: Drumbeats.io Incidents API
  slug: drumbeats-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-incidents-api-openapi.yml
- filename: drumbeats-io-monitors-api-openapi.yml
  format: yaml
  label: Drumbeats.io Monitors API
  slug: drumbeats-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-monitors-api-openapi.yml
- filename: drumbeats-io-notification-channels-api-openapi.yml
  format: yaml
  label: Drumbeats.io Notification Channels API
  slug: drumbeats-io-notification-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-notification-channels-api-openapi.yml
- filename: drumbeats-io-notification-groups-api-openapi.yml
  format: yaml
  label: Drumbeats.io Notification Groups API
  slug: drumbeats-io-notification-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-notification-groups-api-openapi.yml
- filename: drumbeats-io-ping-api-openapi.yml
  format: yaml
  label: Drumbeats.io Ping API
  slug: drumbeats-io-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-ping-api-openapi.yml
- filename: drumbeats-io-projects-api-openapi.yml
  format: yaml
  label: Drumbeats.io Projects API
  slug: drumbeats-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-projects-api-openapi.yml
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
  domain: drumbeats.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 14 21:40:14 2027 GMT
  host: drumbeats.io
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
name: Drumbeats.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Drumbeats.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Drumbeats.io
provider_slug: drumbeats-io
slug: drumbeats-io-domain-security
source_filename: drumbeats-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: drumbeats.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:40:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: drumbeats.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drumbeats-io/security/drumbeats-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Monitoring
- Cron Jobs
- Heartbeat Monitoring
- Uptime Monitoring
- Incident Management
- Alerting
- MCP
- DevOps
---
