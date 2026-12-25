---
api_specs:
- filename: drastro-ai-public-api-openapi.yml
  format: yaml
  label: DrAstro Public API
  slug: drastro-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drastro-ai/openapi/drastro-ai-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: drastro.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 20:45:45 2027 GMT
  host: drastro.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DrAstro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DrAstro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: DrAstro
provider_slug: drastro-ai
slug: drastro-ai-domain-security
source_filename: drastro-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: drastro.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 20:45:45 2027 GMT\n  hsts: false\ndomains:\n- domain: drastro.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drastro-ai/security/drastro-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Astrology
- Vedic Astrology
- Horoscopes
- Birth Charts
- MCP
- AI Agents
---
