---
api_specs:
- filename: edge-delta-access-api-openapi.yml
  format: yaml
  label: Edge Delta Access API
  slug: edge-delta-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-access-api-openapi.yml
- filename: edge-delta-add-source-api-openapi.yml
  format: yaml
  label: Edge Delta Add Source API
  slug: edge-delta-add-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-add-source-api-openapi.yml
- filename: edge-delta-agent-configs-api-openapi.yml
  format: yaml
  label: Edge Delta Agent Configs API
  slug: edge-delta-agent-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-agent-configs-api-openapi.yml
- filename: edge-delta-ai-api-openapi.yml
  format: yaml
  label: Edge Delta AI API
  slug: edge-delta-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-ai-api-openapi.yml
- filename: edge-delta-event-search-api-openapi.yml
  format: yaml
  label: Edge Delta Event Search API
  slug: edge-delta-event-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-event-search-api-openapi.yml
- filename: edge-delta-get-dashboard-api-openapi.yml
  format: yaml
  label: Edge Delta Get Dashboard API
  slug: edge-delta-get-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-get-dashboard-api-openapi.yml
- filename: edge-delta-get-dashboards-api-openapi.yml
  format: yaml
  label: Edge Delta Get Dashboards API
  slug: edge-delta-get-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-get-dashboards-api-openapi.yml
- filename: edge-delta-get-metrics-api-openapi.yml
  format: yaml
  label: Edge Delta Get Metrics API
  slug: edge-delta-get-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-get-metrics-api-openapi.yml
- filename: edge-delta-group-members-api-openapi.yml
  format: yaml
  label: Edge Delta Group Members API
  slug: edge-delta-group-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-group-members-api-openapi.yml
- filename: edge-delta-groups-api-openapi.yml
  format: yaml
  label: Edge Delta Groups API
  slug: edge-delta-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-groups-api-openapi.yml
- filename: edge-delta-integrations-api-openapi.yml
  format: yaml
  label: Edge Delta Integrations API
  slug: edge-delta-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-integrations-api-openapi.yml
- filename: edge-delta-log-search-api-openapi.yml
  format: yaml
  label: Edge Delta Log Search API
  slug: edge-delta-log-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-log-search-api-openapi.yml
- filename: edge-delta-lookup-tables-api-openapi.yml
  format: yaml
  label: Edge Delta Lookup Tables API
  slug: edge-delta-lookup-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-lookup-tables-api-openapi.yml
- filename: edge-delta-pattern-stats-api-openapi.yml
  format: yaml
  label: Edge Delta Pattern Stats API
  slug: edge-delta-pattern-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-pattern-stats-api-openapi.yml
- filename: edge-delta-pipeline-api-openapi.yml
  format: yaml
  label: Edge Delta Pipeline API
  slug: edge-delta-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-pipeline-api-openapi.yml
- filename: edge-delta-public-api-openapi.yml
  format: yaml
  label: Edge Delta Public API
  slug: edge-delta-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-public-api-openapi.yml
- filename: edge-delta-rehydrations-api-openapi.yml
  format: yaml
  label: Edge Delta Rehydrations API
  slug: edge-delta-rehydrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-rehydrations-api-openapi.yml
- filename: edge-delta-servedbymcp-api-openapi.yml
  format: yaml
  label: Edge Delta ServedByMCP API
  slug: edge-delta-servedbymcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-servedbymcp-api-openapi.yml
- filename: edge-delta-users-api-openapi.yml
  format: yaml
  label: Edge Delta Users API
  slug: edge-delta-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: edgedelta.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar 16 06:08:42 2027 GMT
  host: edgedelta.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: docs.edgedelta.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: api.edgedelta.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Edge Delta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Edge Delta, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Edge Delta
provider_slug: edge-delta
slug: edge-delta-domain-security
source_filename: edge-delta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: edgedelta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 06:08:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.edgedelta.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: false\n- host: api.edgedelta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: edgedelta.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edge-delta/security/edge-delta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Observability
- Telemetry Pipelines
- Logging
- Metrics
- Tracing
- Monitoring
- DevOps
- SRE
- Artificial Intelligence
---
