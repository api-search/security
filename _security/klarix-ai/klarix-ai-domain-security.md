---
api_specs:
- filename: klarix-ai-competitive-intelligence-api-openapi.yml
  format: yaml
  label: Klarix Competitive intelligence API
  slug: klarix-ai-competitive-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarix-ai/openapi/klarix-ai-competitive-intelligence-api-openapi.yml
- filename: klarix-ai-diagnostics-api-openapi.yml
  format: yaml
  label: Klarix Diagnostics API
  slug: klarix-ai-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarix-ai/openapi/klarix-ai-diagnostics-api-openapi.yml
- filename: klarix-ai-prospect-universe-api-openapi.yml
  format: yaml
  label: Klarix Prospect universe API
  slug: klarix-ai-prospect-universe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarix-ai/openapi/klarix-ai-prospect-universe-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: klarix.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 04:21:57 2027 GMT
  host: klarix.ai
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
- cert_expires: Feb  2 17:31:09 2027 GMT
  host: api.klarix.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Klarix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Klarix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Klarix
provider_slug: klarix-ai
slug: klarix-ai-domain-security
source_filename: klarix-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: klarix.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 04:21:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.klarix.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 17:31:09 2027 GMT\n  hsts: null\ndomains:\n- domain: klarix.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/klarix-ai/security/klarix-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Competitive Intelligence
- Software-as-a-Service
- Manufacturing
- Recruiting
- Fintech
- Healthcare
- Logistics
- Energy
---
