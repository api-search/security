---
api_specs:
- filename: openpipe-check-cache-api-openapi.yml
  format: yaml
  label: OpenPipe Check Cache API
  slug: openpipe-check-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpipe/openapi/openpipe-check-cache-api-openapi.yml
- filename: openpipe-criteria-api-openapi.yml
  format: yaml
  label: OpenPipe Criteria API
  slug: openpipe-criteria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpipe/openapi/openpipe-criteria-api-openapi.yml
- filename: openpipe-datasets-api-openapi.yml
  format: yaml
  label: OpenPipe Datasets API
  slug: openpipe-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpipe/openapi/openpipe-datasets-api-openapi.yml
- filename: openpipe-local-testing-only-get-latest-logged-call-api-openapi.yml
  format: yaml
  label: OpenPipe Local Testing Only Get Latest Logged Call API
  slug: openpipe-local-testing-only-get-latest-logged-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpipe/openapi/openpipe-local-testing-only-get-latest-logged-call-api-openapi.yml
- filename: openpipe-logs-api-openapi.yml
  format: yaml
  label: OpenPipe Logs API
  slug: openpipe-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpipe/openapi/openpipe-logs-api-openapi.yml
- filename: openpipe-models-api-openapi.yml
  format: yaml
  label: OpenPipe Models API
  slug: openpipe-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpipe/openapi/openpipe-models-api-openapi.yml
- filename: openpipe-report-anthropic-api-openapi.yml
  format: yaml
  label: OpenPipe Report Anthropic API
  slug: openpipe-report-anthropic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpipe/openapi/openpipe-report-anthropic-api-openapi.yml
- filename: openpipe-report-api-openapi.yml
  format: yaml
  label: OpenPipe Report API
  slug: openpipe-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpipe/openapi/openpipe-report-api-openapi.yml
- filename: openpipe-unstable-api-openapi.yml
  format: yaml
  label: OpenPipe Unstable API
  slug: openpipe-unstable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpipe/openapi/openpipe-unstable-api-openapi.yml
- filename: openpipe-chat-completions-api-openapi.yml
  format: yaml
  label: OpenPipe Chat Completions API
  slug: openpipe-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpipe/openapi/openpipe-chat-completions-api-openapi.yml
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
  domain: openpipe.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  7 21:22:55 2027 GMT
  host: openpipe.ai
  hsts: false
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
- host: docs.openpipe.ai
  https: false
  https_record:
    present: false
- host: api.openpipe.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenPipe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenPipe, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OpenPipe
provider_slug: openpipe
slug: openpipe-domain-security
source_filename: openpipe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openpipe.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:22:55 2027 GMT\n  hsts: false\n- host: docs.openpipe.ai\n  https_record:\n    present: false\n  https: false\n- host: api.openpipe.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: openpipe.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openpipe/security/openpipe-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- LLM
- Fine-Tuning
- Distillation
- Inference
- OpenAI-Compatible
- Anthropic Compatible
- Caching
---
