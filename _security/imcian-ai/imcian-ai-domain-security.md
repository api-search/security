---
api_specs:
- filename: imcian-ai-well-known-api-openapi.yml
  format: yaml
  label: Cian .well Known API
  slug: imcian-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imcian-ai/openapi/imcian-ai-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-23'
    index:
    - alpn:
      - h2
      target: imcian.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: imcian.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 23 20:54:03 2027 GMT
  host: imcian.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cian, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Cian
provider_slug: imcian-ai
slug: imcian-ai-domain-security
source_filename: imcian-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imcian.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 20:54:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: imcian.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: true\n    index:\n    - target: imcian.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/imcian-ai/security/imcian-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Websites
- MCP
- A2A
- Wales
- Conversational AI
---
