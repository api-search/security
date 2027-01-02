---
api_specs:
- filename: promptground-api-v1-api-openapi.yml
  format: yaml
  label: PromptGround API v1 API
  slug: promptground-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptground/openapi/promptground-api-v1-api-openapi.yml
- filename: promptground-api-v2-api-openapi.yml
  format: yaml
  label: PromptGround API v2 API
  slug: promptground-api-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptground/openapi/promptground-api-v2-api-openapi.yml
- filename: promptground-invites-api-openapi.yml
  format: yaml
  label: PromptGround Invites API
  slug: promptground-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptground/openapi/promptground-invites-api-openapi.yml
- filename: promptground-models-api-openapi.yml
  format: yaml
  label: PromptGround Models API
  slug: promptground-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptground/openapi/promptground-models-api-openapi.yml
- filename: promptground-payments-api-openapi.yml
  format: yaml
  label: PromptGround Payments API
  slug: promptground-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptground/openapi/promptground-payments-api-openapi.yml
- filename: promptground-projects-api-openapi.yml
  format: yaml
  label: PromptGround Projects API
  slug: promptground-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptground/openapi/promptground-projects-api-openapi.yml
- filename: promptground-prompts-api-openapi.yml
  format: yaml
  label: PromptGround Prompts API
  slug: promptground-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptground/openapi/promptground-prompts-api-openapi.yml
- filename: promptground-sessions-api-openapi.yml
  format: yaml
  label: PromptGround Sessions API
  slug: promptground-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptground/openapi/promptground-sessions-api-openapi.yml
- filename: promptground-settings-api-openapi.yml
  format: yaml
  label: PromptGround Settings API
  slug: promptground-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptground/openapi/promptground-settings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: promptground.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 15:51:48 2027 GMT
  host: promptground.io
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
name: PromptGround Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PromptGround, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PromptGround
provider_slug: promptground
slug: promptground-domain-security
source_filename: promptground-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: promptground.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:51:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: promptground.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/promptground/security/promptground-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Prompt Engineering
- Collaboration
- Analytics
- SDK
---
