---
api_specs:
- filename: cekura-ai-ai-agents-api-openapi.yml
  format: yaml
  label: Cekura AI Agents API
  slug: cekura-ai-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-ai-agents-api-openapi.yml
- filename: cekura-ai-call-logs-api-openapi.yml
  format: yaml
  label: Cekura Call Logs API
  slug: cekura-ai-call-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-call-logs-api-openapi.yml
- filename: cekura-ai-dashboards-api-openapi.yml
  format: yaml
  label: Cekura Dashboards API
  slug: cekura-ai-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-dashboards-api-openapi.yml
- filename: cekura-ai-evaluators-api-openapi.yml
  format: yaml
  label: Cekura Evaluators API
  slug: cekura-ai-evaluators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-evaluators-api-openapi.yml
- filename: cekura-ai-metrics-api-openapi.yml
  format: yaml
  label: Cekura Metrics API
  slug: cekura-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-metrics-api-openapi.yml
- filename: cekura-ai-observability-api-openapi.yml
  format: yaml
  label: Cekura Observability API
  slug: cekura-ai-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-observability-api-openapi.yml
- filename: cekura-ai-results-api-openapi.yml
  format: yaml
  label: Cekura Results API
  slug: cekura-ai-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-results-api-openapi.yml
- filename: cekura-ai-runs-api-openapi.yml
  format: yaml
  label: Cekura Runs API
  slug: cekura-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-runs-api-openapi.yml
- filename: cekura-ai-scenarios-api-openapi.yml
  format: yaml
  label: Cekura Scenarios API
  slug: cekura-ai-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-scenarios-api-openapi.yml
- filename: cekura-ai-schedules-api-openapi.yml
  format: yaml
  label: Cekura Schedules API
  slug: cekura-ai-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-schedules-api-openapi.yml
- filename: cekura-ai-slack-api-openapi.yml
  format: yaml
  label: Cekura Slack API
  slug: cekura-ai-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-slack-api-openapi.yml
- filename: cekura-ai-test-framework-api-openapi.yml
  format: yaml
  label: Cekura Test Framework API
  slug: cekura-ai-test-framework-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-test-framework-api-openapi.yml
- filename: cekura-ai-user-api-openapi.yml
  format: yaml
  label: Cekura User API
  slug: cekura-ai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-user-api-openapi.yml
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
  domain: cekura.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 17 15:08:56 2027 GMT
  host: cekura.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 08:16:01 2027 GMT
  host: docs.cekura.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jun  5 00:04:47 2027 GMT
  host: api.cekura.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cekura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cekura, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cekura
provider_slug: cekura-ai
slug: cekura-ai-domain-security
source_filename: cekura-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cekura.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:08:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.cekura.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 08:16:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cekura.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 00:04:47 2027 GMT\n  hsts: null\ndomains:\n- domain: cekura.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cekura-ai/security/cekura-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Voice AI
- QA
- Testing
- Benchmarking
---
