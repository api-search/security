---
api_specs:
- filename: veltake-ai-account-api-openapi.yml
  format: yaml
  label: Veltake AI Account API
  slug: veltake-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-account-api-openapi.yml
- filename: veltake-ai-chat-api-openapi.yml
  format: yaml
  label: Veltake AI Chat API
  slug: veltake-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-chat-api-openapi.yml
- filename: veltake-ai-models-api-openapi.yml
  format: yaml
  label: Veltake AI Models API
  slug: veltake-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-models-api-openapi.yml
- filename: veltake-ai-predictions-api-openapi.yml
  format: yaml
  label: Veltake AI Predictions API
  slug: veltake-ai-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-predictions-api-openapi.yml
- filename: veltake-ai-uploads-api-openapi.yml
  format: yaml
  label: Veltake AI Uploads API
  slug: veltake-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-uploads-api-openapi.yml
- filename: veltake-ai-webhooks-api-openapi.yml
  format: yaml
  label: Veltake AI Webhooks API
  slug: veltake-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: veltake.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 13 06:40:14 2027 GMT
  host: veltake.ai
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
name: Veltake AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veltake AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Veltake AI
provider_slug: veltake-ai
slug: veltake-ai-domain-security
source_filename: veltake-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veltake.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:40:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: veltake.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veltake-ai/security/veltake-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Generative AI
- Video Generation
- Image Generation
- MCP
- Media
---
