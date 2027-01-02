---
api_specs:
- filename: llmintel-ai-compare-api-openapi.yml
  format: yaml
  label: llmintel-ai Compare API
  slug: llmintel-ai-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmintel-ai/openapi/llmintel-ai-compare-api-openapi.yml
- filename: llmintel-ai-events-api-openapi.yml
  format: yaml
  label: llmintel-ai Events API
  slug: llmintel-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmintel-ai/openapi/llmintel-ai-events-api-openapi.yml
- filename: llmintel-ai-models-api-openapi.yml
  format: yaml
  label: llmintel-ai Models API
  slug: llmintel-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmintel-ai/openapi/llmintel-ai-models-api-openapi.yml
- filename: llmintel-ai-status-api-openapi.yml
  format: yaml
  label: llmintel-ai Status API
  slug: llmintel-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmintel-ai/openapi/llmintel-ai-status-api-openapi.yml
- filename: llmintel-ai-telemetry-api-openapi.yml
  format: yaml
  label: llmintel-ai Telemetry API
  slug: llmintel-ai-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmintel-ai/openapi/llmintel-ai-telemetry-api-openapi.yml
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
  domain: llmintel.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 02:09:39 2027 GMT
  host: llmintel.ai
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
name: llmintel-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for llmintel-ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: llmintel-ai
provider_slug: llmintel-ai
slug: llmintel-ai-domain-security
source_filename: llmintel-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: llmintel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:09:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: llmintel.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/llmintel-ai/security/llmintel-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Cost
- Observability
- Telemetry
- Generative AI
---
