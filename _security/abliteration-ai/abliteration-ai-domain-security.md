---
api_specs:
- filename: abliteration-ai-administration-api-openapi.yml
  format: yaml
  label: Abliteration Administration API
  slug: abliteration-ai-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-administration-api-openapi.yml
- filename: abliteration-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Abliteration Chat Completions API
  slug: abliteration-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-chat-completions-api-openapi.yml
- filename: abliteration-ai-credits-api-openapi.yml
  format: yaml
  label: Abliteration Credits API
  slug: abliteration-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-credits-api-openapi.yml
- filename: abliteration-ai-health-api-openapi.yml
  format: yaml
  label: Abliteration Health API
  slug: abliteration-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-health-api-openapi.yml
- filename: abliteration-ai-messages-api-openapi.yml
  format: yaml
  label: Abliteration Messages API
  slug: abliteration-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-messages-api-openapi.yml
- filename: abliteration-ai-models-api-openapi.yml
  format: yaml
  label: Abliteration Models API
  slug: abliteration-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-models-api-openapi.yml
- filename: abliteration-ai-responses-api-openapi.yml
  format: yaml
  label: Abliteration Responses API
  slug: abliteration-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-responses-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: abliteration.ai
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
- cert_expires: Feb 23 06:01:35 2027 GMT
  host: abliteration.ai
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Abliteration Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abliteration, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Abliteration
provider_slug: abliteration-ai
slug: abliteration-ai-domain-security
source_filename: abliteration-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abliteration.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:01:35 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: abliteration.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abliteration-ai/security/abliteration-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Large Language Models
- Inference
- Cybersecurity
- Red Teaming
- Guardrails
- OpenAI Compatible
- MCP
---
