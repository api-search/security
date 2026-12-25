---
api_specs:
- filename: livecore-ai-misc-api-openapi.yml
  format: yaml
  label: Levea Misc API
  slug: livecore-ai-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livecore-ai/openapi/livecore-ai-misc-api-openapi.yml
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
  domain: livecore.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: livecore.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Levea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Levea, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Levea
provider_slug: livecore-ai
slug: livecore-ai-domain-security
source_filename: livecore-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: livecore.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: livecore.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/livecore-ai/security/livecore-ai-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Video Editing
- Artificial Intelligence
- AI Agents
- MCP
- Captions
- Media
- OAuth
---
