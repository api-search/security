---
api_specs:
- filename: reps-log-com-breakdown-api-openapi.yml
  format: yaml
  label: REPSLog Breakdown API
  slug: reps-log-com-breakdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-breakdown-api-openapi.yml
- filename: reps-log-com-categories-api-openapi.yml
  format: yaml
  label: REPSLog Categories API
  slug: reps-log-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-categories-api-openapi.yml
- filename: reps-log-com-dashboard-api-openapi.yml
  format: yaml
  label: REPSLog Dashboard API
  slug: reps-log-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-dashboard-api-openapi.yml
- filename: reps-log-com-goal-progress-api-openapi.yml
  format: yaml
  label: REPSLog Goal Progress API
  slug: reps-log-com-goal-progress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-goal-progress-api-openapi.yml
- filename: reps-log-com-hours-summary-api-openapi.yml
  format: yaml
  label: REPSLog Hours Summary API
  slug: reps-log-com-hours-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-hours-summary-api-openapi.yml
- filename: reps-log-com-me-api-openapi.yml
  format: yaml
  label: REPSLog Me API
  slug: reps-log-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-me-api-openapi.yml
- filename: reps-log-com-participants-api-openapi.yml
  format: yaml
  label: REPSLog Participants API
  slug: reps-log-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-participants-api-openapi.yml
- filename: reps-log-com-properties-api-openapi.yml
  format: yaml
  label: REPSLog Properties API
  slug: reps-log-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-properties-api-openapi.yml
- filename: reps-log-com-stats-api-openapi.yml
  format: yaml
  label: REPSLog Stats API
  slug: reps-log-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-stats-api-openapi.yml
- filename: reps-log-com-time-logs-api-openapi.yml
  format: yaml
  label: REPSLog Time Logs API
  slug: reps-log-com-time-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-time-logs-api-openapi.yml
- filename: reps-log-com-user-settings-api-openapi.yml
  format: yaml
  label: REPSLog User Settings API
  slug: reps-log-com-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-user-settings-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-23'
    index:
    - alpn:
      - h2
      target: api.reps-log.com
    published: true
  dnssec: true
  domain: reps-log.com
  spf: true
hosts:
- cert_expires: Feb 20 23:55:18 2027 GMT
  host: reps-log.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: REPSLog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for REPSLog, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: REPSLog
provider_slug: reps-log-com
slug: reps-log-com-domain-security
source_filename: reps-log-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reps-log.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:55:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: reps-log.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: true\n    index:\n    - target: api.reps-log.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/reps-log-com/security/reps-log-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Real Estate
- Tax Compliance
- Time Tracking
---
