---
api_specs:
- filename: lm-studio-anthropic-compatibility-api-openapi.yml
  format: yaml
  label: LM Studio Anthropic Compatibility API
  slug: lm-studio-anthropic-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lm-studio/openapi/lm-studio-anthropic-compatibility-api-openapi.yml
- filename: lm-studio-chat-api-openapi.yml
  format: yaml
  label: LM Studio Chat API
  slug: lm-studio-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lm-studio/openapi/lm-studio-chat-api-openapi.yml
- filename: lm-studio-models-api-openapi.yml
  format: yaml
  label: LM Studio Models API
  slug: lm-studio-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lm-studio/openapi/lm-studio-models-api-openapi.yml
- filename: lm-studio-openai-compatibility-api-openapi.yml
  format: yaml
  label: LM Studio OpenAI Compatibility API
  slug: lm-studio-openai-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lm-studio/openapi/lm-studio-openai-compatibility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@lmstudio.ai"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: lmstudio.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 16:01:33 2027 GMT
  host: lmstudio.ai
  hsts: false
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
name: LM Studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LM Studio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: LM Studio
provider_slug: lm-studio
slug: lm-studio-domain-security
source_filename: lm-studio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lmstudio.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:01:33 2027 GMT\n  hsts: false\ndomains:\n- domain: lmstudio.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@lmstudio.ai\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lm-studio/security/lm-studio-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Local LLM
- Machine Learning
- Inference
- Developer Tools
- LLM
- MCP
- SDK
- Desktop Application
---
