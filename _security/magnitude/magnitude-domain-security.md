---
api_specs:
- filename: magnitude-anthropic-api-openapi.yml
  format: yaml
  label: Magnitude Anthropic API
  slug: magnitude-anthropic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-anthropic-api-openapi.yml
- filename: magnitude-candidates-api-openapi.yml
  format: yaml
  label: Magnitude Candidates API
  slug: magnitude-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-candidates-api-openapi.yml
- filename: magnitude-chat-api-openapi.yml
  format: yaml
  label: Magnitude Chat API
  slug: magnitude-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-chat-api-openapi.yml
- filename: magnitude-downloads-api-openapi.yml
  format: yaml
  label: Magnitude Downloads API
  slug: magnitude-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-downloads-api-openapi.yml
- filename: magnitude-explore-api-openapi.yml
  format: yaml
  label: Magnitude Explore API
  slug: magnitude-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-explore-api-openapi.yml
- filename: magnitude-hugging-face-api-openapi.yml
  format: yaml
  label: Magnitude Hugging Face API
  slug: magnitude-hugging-face-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-hugging-face-api-openapi.yml
- filename: magnitude-inference-api-openapi.yml
  format: yaml
  label: Magnitude Inference API
  slug: magnitude-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-inference-api-openapi.yml
- filename: magnitude-local-models-api-openapi.yml
  format: yaml
  label: Magnitude Local Models API
  slug: magnitude-local-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-local-models-api-openapi.yml
- filename: magnitude-models-api-openapi.yml
  format: yaml
  label: Magnitude Models API
  slug: magnitude-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-models-api-openapi.yml
- filename: magnitude-system-api-openapi.yml
  format: yaml
  label: Magnitude System API
  slug: magnitude-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: magnitude.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 11 20:52:12 2027 GMT
  host: magnitude.dev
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
name: Magnitude Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Magnitude, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Magnitude
provider_slug: magnitude
slug: magnitude-domain-security
source_filename: magnitude-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: magnitude.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 20:52:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: magnitude.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magnitude/security/magnitude-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Local Inference
- Open Source
- Large Language Models
- Developer Tools
- CLI
- OpenAI Compatible
---
