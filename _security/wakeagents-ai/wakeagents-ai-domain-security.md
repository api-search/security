---
api_specs:
- filename: wakeagents-ai-oauth-api-openapi.yml
  format: yaml
  label: Wake OAuth API
  slug: wakeagents-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakeagents-ai/openapi/wakeagents-ai-oauth-api-openapi.yml
- filename: wakeagents-ai-wake-api-openapi.yml
  format: yaml
  label: Wake Wake API
  slug: wakeagents-ai-wake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakeagents-ai/openapi/wakeagents-ai-wake-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      target: wakeagents.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: wakeagents.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 17:03:48 2027 GMT
  host: wakeagents.ai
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
name: Wake Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wake, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Wake
provider_slug: wakeagents-ai
slug: wakeagents-ai-domain-security
source_filename: wakeagents-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wakeagents.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:03:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wakeagents.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: wakeagents.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/wakeagents-ai/security/wakeagents-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Agent Readiness
- Agent Analytics
- AI Agents
- MCP
- Web Analytics
- E-Commerce
- Developer Tools
---
