---
api_specs:
- filename: flexai-completions-api-openapi.yml
  format: yaml
  label: FlexAI Completions API
  slug: flexai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexai/openapi/flexai-completions-api-openapi.yml
- filename: flexai-embeddings-api-openapi.yml
  format: yaml
  label: FlexAI Embeddings API
  slug: flexai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexai/openapi/flexai-embeddings-api-openapi.yml
- filename: flexai-models-api-openapi.yml
  format: yaml
  label: FlexAI Models API
  slug: flexai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexai/openapi/flexai-models-api-openapi.yml
- filename: flexai-usage-api-openapi.yml
  format: yaml
  label: FlexAI Usage API
  slug: flexai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexai/openapi/flexai-usage-api-openapi.yml
- filename: flexai-chat-completions-api-openapi.yml
  format: yaml
  label: FlexAI Chat Completions API
  slug: flexai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexai/openapi/flexai-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: flex.ai
  mta_sts: false
  mx: 2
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
  - stripe
hosts:
- cert_expires: Jan 23 16:46:35 2027 GMT
  host: www.flex.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 02:16:57 2027 GMT
  host: docs.flex.ai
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
- cert_expires: Feb 20 16:06:50 2027 GMT
  host: tokens.flex.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FlexAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlexAI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: FlexAI
provider_slug: flexai
slug: flexai-domain-security
source_filename: flexai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flex.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 16:46:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.flex.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:16:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: tokens.flex.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 16:06:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flex.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"\
  letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flexai/security/flexai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Inference
- LLM
- OpenAI-Compatible
- GPU Compute
- Embeddings
- Fine-Tuning
- Agents
---
