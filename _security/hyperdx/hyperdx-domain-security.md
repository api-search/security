---
api_specs:
- filename: hyperdx-alerts-api-openapi.yml
  format: yaml
  label: HyperDX Alerts API
  slug: hyperdx-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdx/openapi/hyperdx-alerts-api-openapi.yml
- filename: hyperdx-charts-api-openapi.yml
  format: yaml
  label: HyperDX Charts API
  slug: hyperdx-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdx/openapi/hyperdx-charts-api-openapi.yml
- filename: hyperdx-connections-api-openapi.yml
  format: yaml
  label: HyperDX Connections API
  slug: hyperdx-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdx/openapi/hyperdx-connections-api-openapi.yml
- filename: hyperdx-dashboards-api-openapi.yml
  format: yaml
  label: HyperDX Dashboards API
  slug: hyperdx-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdx/openapi/hyperdx-dashboards-api-openapi.yml
- filename: hyperdx-saved-searches-api-openapi.yml
  format: yaml
  label: HyperDX Saved Searches API
  slug: hyperdx-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdx/openapi/hyperdx-saved-searches-api-openapi.yml
- filename: hyperdx-search-api-openapi.yml
  format: yaml
  label: HyperDX Search API
  slug: hyperdx-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdx/openapi/hyperdx-search-api-openapi.yml
- filename: hyperdx-sources-api-openapi.yml
  format: yaml
  label: HyperDX Sources API
  slug: hyperdx-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdx/openapi/hyperdx-sources-api-openapi.yml
- filename: hyperdx-team-api-openapi.yml
  format: yaml
  label: HyperDX Team API
  slug: hyperdx-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdx/openapi/hyperdx-team-api-openapi.yml
- filename: hyperdx-webhooks-api-openapi.yml
  format: yaml
  label: HyperDX Webhooks API
  slug: hyperdx-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdx/openapi/hyperdx-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hyperdx.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 14:05:25 2027 GMT
  host: www.hyperdx.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 00:08:48 2027 GMT
  host: api.hyperdx.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HyperDX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HyperDX, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HyperDX
provider_slug: hyperdx
slug: hyperdx-domain-security
source_filename: hyperdx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hyperdx.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:05:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hyperdx.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 00:08:48 2027 GMT\n  hsts: null\ndomains:\n- domain: hyperdx.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperdx/security/hyperdx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Observability
- Monitoring
- Logging
- Tracing
- Metrics
- OpenTelemetry
- ClickHouse
- Open Source
- Alerting
- Dashboards
- Session Replay
- Developer Tools
- Agents
---
