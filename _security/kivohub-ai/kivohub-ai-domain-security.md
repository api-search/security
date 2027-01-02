---
api_specs:
- filename: kivohub-ai-health-controller-api-openapi.yml
  format: yaml
  label: KivoHub Health Controller API
  slug: kivohub-ai-health-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-health-controller-api-openapi.yml
- filename: kivohub-ai-media-controller-api-openapi.yml
  format: yaml
  label: KivoHub Media Controller API
  slug: kivohub-ai-media-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-media-controller-api-openapi.yml
- filename: kivohub-ai-mensagens-api-openapi.yml
  format: yaml
  label: KivoHub Mensagens API
  slug: kivohub-ai-mensagens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-mensagens-api-openapi.yml
- filename: kivohub-ai-numeros-api-openapi.yml
  format: yaml
  label: KivoHub Números API
  slug: kivohub-ai-numeros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-numeros-api-openapi.yml
- filename: kivohub-ai-templates-api-openapi.yml
  format: yaml
  label: KivoHub Templates API
  slug: kivohub-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-templates-api-openapi.yml
- filename: kivohub-ai-webhooks-api-openapi.yml
  format: yaml
  label: KivoHub Webhooks API
  slug: kivohub-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kivohub.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 07:46:04 2027 GMT
  host: kivohub.ai
  hsts: true
  hsts_max_age: 63072000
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
name: KivoHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KivoHub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: KivoHub
provider_slug: kivohub-ai
slug: kivohub-ai-domain-security
source_filename: kivohub-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kivohub.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 07:46:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kivohub.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kivohub-ai/security/kivohub-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- WhatsApp
- Messaging
- AI Agents
- MCP
- Legal Research
- Brazil
- Customer Service
- Chatbots
- Legislation
---
