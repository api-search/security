---
api_specs:
- filename: fireworks-ai-anthropic-messages-openapi-other-api-openapi.yml
  format: yaml
  label: Fireworks AI anthropic-messages.openapi_other API
  slug: fireworks-ai-anthropic-messages-openapi-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fireworks-ai/openapi/fireworks-ai-anthropic-messages-openapi-other-api-openapi.yml
- filename: fireworks-ai-gateway-extra-openapi-gateway-api-openapi.yml
  format: yaml
  label: Fireworks AI gateway-extra.openapi_Gateway API
  slug: fireworks-ai-gateway-extra-openapi-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fireworks-ai/openapi/fireworks-ai-gateway-extra-openapi-gateway-api-openapi.yml
- filename: fireworks-ai-gateway-openapi-gateway-api-openapi.yml
  format: yaml
  label: Fireworks AI Gateway.openapi Gateway API
  slug: fireworks-ai-gateway-openapi-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fireworks-ai/openapi/fireworks-ai-gateway-openapi-gateway-api-openapi.yml
- filename: fireworks-ai-responses-openapi-other-api-openapi.yml
  format: yaml
  label: Fireworks AI Responses.openapi Other API
  slug: fireworks-ai-responses-openapi-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fireworks-ai/openapi/fireworks-ai-responses-openapi-other-api-openapi.yml
- filename: fireworks-ai-text-completion-openapi-other-api-openapi.yml
  format: yaml
  label: Fireworks AI Text Completion.openapi Other API
  slug: fireworks-ai-text-completion-openapi-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fireworks-ai/openapi/fireworks-ai-text-completion-openapi-other-api-openapi.yml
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
  domain: fireworks.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Mar 11 22:29:16 2027 GMT
  host: fireworks.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 05:26:59 2027 GMT
  host: docs.fireworks.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: api.fireworks.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fireworks AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fireworks AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fireworks AI
provider_slug: fireworks-ai
slug: fireworks-ai-domain-security
source_filename: fireworks-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fireworks.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 22:29:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.fireworks.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 05:26:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.fireworks.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fireworks.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fireworks-ai/security/fireworks-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Inference
- Multi-Modal
- Fine-Tuning
- GPU
---
