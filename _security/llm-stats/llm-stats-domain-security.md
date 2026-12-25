---
api_specs:
- filename: llm-stats-account-api-openapi.yml
  format: yaml
  label: LLM Stats Account API
  slug: llm-stats-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-account-api-openapi.yml
- filename: llm-stats-benchmarks-api-openapi.yml
  format: yaml
  label: LLM Stats Benchmarks API
  slug: llm-stats-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-benchmarks-api-openapi.yml
- filename: llm-stats-changes-api-openapi.yml
  format: yaml
  label: LLM Stats Changes API
  slug: llm-stats-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-changes-api-openapi.yml
- filename: llm-stats-models-api-openapi.yml
  format: yaml
  label: LLM Stats Models API
  slug: llm-stats-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-models-api-openapi.yml
- filename: llm-stats-rankings-api-openapi.yml
  format: yaml
  label: LLM Stats Rankings API
  slug: llm-stats-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-rankings-api-openapi.yml
- filename: llm-stats-scores-api-openapi.yml
  format: yaml
  label: LLM Stats Scores API
  slug: llm-stats-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-scores-api-openapi.yml
- filename: llm-stats-snapshots-api-openapi.yml
  format: yaml
  label: LLM Stats Snapshots API
  slug: llm-stats-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-snapshots-api-openapi.yml
- filename: llm-stats-updates-api-openapi.yml
  format: yaml
  label: LLM Stats Updates API
  slug: llm-stats-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-updates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: llm-stats.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 00:53:09 2027 GMT
  host: llm-stats.com
  hsts: true
  hsts_max_age: 63072000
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
name: LLM Stats Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LLM Stats, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: LLM Stats
provider_slug: llm-stats
slug: llm-stats-domain-security
source_filename: llm-stats-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: llm-stats.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 00:53:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: llm-stats.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/llm-stats/security/llm-stats-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Large Language Models
- Benchmarks
- Leaderboards
- AI Model Pricing
- MCP
- Evaluation
---
