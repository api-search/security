---
api_specs:
- filename: promptanything-io-balance-api-openapi.yml
  format: yaml
  label: Prompt Anything Balance API
  slug: promptanything-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-balance-api-openapi.yml
- filename: promptanything-io-improve-api-openapi.yml
  format: yaml
  label: Prompt Anything Improve API
  slug: promptanything-io-improve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-improve-api-openapi.yml
- filename: promptanything-io-prompts-api-openapi.yml
  format: yaml
  label: Prompt Anything Prompts API
  slug: promptanything-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-prompts-api-openapi.yml
- filename: promptanything-io-runs-api-openapi.yml
  format: yaml
  label: Prompt Anything Runs API
  slug: promptanything-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptanything-io/openapi/promptanything-io-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: promptanything.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 13:32:13 2027 GMT
  host: promptanything.io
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
name: Prompt Anything Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prompt Anything, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prompt Anything
provider_slug: promptanything-io
slug: promptanything-io-domain-security
source_filename: promptanything-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: promptanything.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 13:32:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: promptanything.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/promptanything-io/security/promptanything-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Prompt Engineering
- Artificial Intelligence
- Generative AI
- LLM
- MCP
- Productivity
- Webhook
---
