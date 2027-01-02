---
api_specs:
- filename: patchwell-io-account-api-openapi.yml
  format: yaml
  label: Patchwell Account API
  slug: patchwell-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-account-api-openapi.yml
- filename: patchwell-io-batches-api-openapi.yml
  format: yaml
  label: Patchwell Batches API
  slug: patchwell-io-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-batches-api-openapi.yml
- filename: patchwell-io-clean-data-api-openapi.yml
  format: yaml
  label: Patchwell Clean Data API
  slug: patchwell-io-clean-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-clean-data-api-openapi.yml
- filename: patchwell-io-clip-api-openapi.yml
  format: yaml
  label: Patchwell Clip API
  slug: patchwell-io-clip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-clip-api-openapi.yml
- filename: patchwell-io-credits-api-openapi.yml
  format: yaml
  label: Patchwell Credits API
  slug: patchwell-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-credits-api-openapi.yml
- filename: patchwell-io-export-api-openapi.yml
  format: yaml
  label: Patchwell Export API
  slug: patchwell-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-export-api-openapi.yml
- filename: patchwell-io-jobs-api-openapi.yml
  format: yaml
  label: Patchwell Jobs API
  slug: patchwell-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-jobs-api-openapi.yml
- filename: patchwell-io-me-api-openapi.yml
  format: yaml
  label: Patchwell Me API
  slug: patchwell-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-me-api-openapi.yml
- filename: patchwell-io-presets-api-openapi.yml
  format: yaml
  label: Patchwell Presets API
  slug: patchwell-io-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-presets-api-openapi.yml
- filename: patchwell-io-quotes-api-openapi.yml
  format: yaml
  label: Patchwell Quotes API
  slug: patchwell-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-quotes-api-openapi.yml
- filename: patchwell-io-rename-api-openapi.yml
  format: yaml
  label: Patchwell Rename API
  slug: patchwell-io-rename-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-rename-api-openapi.yml
- filename: patchwell-io-research-api-openapi.yml
  format: yaml
  label: Patchwell Research API
  slug: patchwell-io-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-research-api-openapi.yml
- filename: patchwell-io-run-api-openapi.yml
  format: yaml
  label: Patchwell Run API
  slug: patchwell-io-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-run-api-openapi.yml
- filename: patchwell-io-status-api-openapi.yml
  format: yaml
  label: Patchwell Status API
  slug: patchwell-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-status-api-openapi.yml
- filename: patchwell-io-tools-api-openapi.yml
  format: yaml
  label: Patchwell Tools API
  slug: patchwell-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-tools-api-openapi.yml
- filename: patchwell-io-transcribe-api-openapi.yml
  format: yaml
  label: Patchwell Transcribe API
  slug: patchwell-io-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-transcribe-api-openapi.yml
- filename: patchwell-io-webhooks-api-openapi.yml
  format: yaml
  label: Patchwell Webhooks API
  slug: patchwell-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: patchwell.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 14:14:04 2027 GMT
  host: patchwell.io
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
name: Patchwell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patchwell, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Patchwell
provider_slug: patchwell-io
slug: patchwell-io-domain-security
source_filename: patchwell-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patchwell.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:14:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: patchwell.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/patchwell-io/security/patchwell-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Transcription
- Speech-to-Text
- Research
- Data Cleaning
- MCP
- AI Agents
- x402
- Pay-per-call
---
