---
api_specs:
- filename: 40rty-ai-audit-api-openapi.yml
  format: yaml
  label: 40rty Audit API
  slug: 40rty-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/40rty-ai/openapi/40rty-ai-audit-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      target: 40rty.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: 40rty.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar 17 11:53:59 2027 GMT
  host: 40rty.ai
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
name: 40rty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 40rty, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: 40rty
provider_slug: 40rty-ai
slug: 40rty-ai-domain-security
source_filename: 40rty-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 40rty.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 11:53:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: 40rty.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: 40rty.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/40rty-ai/security/40rty-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Agentic Commerce
- Shopify
- E-Commerce
- AI Agents
- MCP
- Answer Engine Optimization
- Product Catalog
---
