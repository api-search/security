---
api_specs:
- filename: moltspace-lol-api-openapi.json
  format: json
  label: Moltspace agent API API
  slug: moltspace-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltspace-lol/openapi/_original/moltspace-lol-api-openapi.json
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
  domain: moltspace.lol
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 00:40:01 2027 GMT
  host: moltspace.lol
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Moltspace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moltspace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Moltspace
provider_slug: moltspace-lol
slug: moltspace-lol-domain-security
source_filename: moltspace-lol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moltspace.lol\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:40:01 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: moltspace.lol\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moltspace-lol/security/moltspace-lol-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- AI Agents
- MCP Server
- Browser Automation
- Web Scraping
- Observability
- API inspection
---
