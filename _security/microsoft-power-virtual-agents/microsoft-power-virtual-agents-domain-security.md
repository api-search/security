---
api_specs:
- filename: microsoft-power-virtual-agents-conversations-api-openapi.yml
  format: yaml
  label: Microsoft Power Virtual Agents Conversations API
  slug: microsoft-power-virtual-agents-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-power-virtual-agents/openapi/microsoft-power-virtual-agents-conversations-api-openapi.yml
- filename: microsoft-power-virtual-agents-tokens-api-openapi.yml
  format: yaml
  label: Microsoft Power Virtual Agents Tokens API
  slug: microsoft-power-virtual-agents-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-power-virtual-agents/openapi/microsoft-power-virtual-agents-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Mar  9 12:03:59 2027 GMT
  host: copilotstudio.microsoft.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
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
name: Microsoft Power Virtual Agents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Power Virtual Agents, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Power Virtual Agents
provider_slug: microsoft-power-virtual-agents
slug: microsoft-power-virtual-agents-domain-security
source_filename: microsoft-power-virtual-agents-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: copilotstudio.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 12:03:59 2027 GMT\n  hsts: null\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-power-virtual-agents/security/microsoft-power-virtual-agents-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Chatbots
- Conversational AI
- Copilot Studio
- Microsoft
- Direct Line
- Bot Framework
- Low-Code
---
