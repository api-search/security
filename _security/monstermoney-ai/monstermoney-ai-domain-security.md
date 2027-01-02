---
api_specs:
- filename: monstermoney-ai-openapi-generated.yml
  format: yaml
  label: MON$TER Agent Challenge REST API
  slug: agent-challenge-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monstermoney-ai/openapi/_ae-authored/monstermoney-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: monstermoney.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 00:40:53 2027 GMT
  host: monstermoney.ai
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
name: MON$TER MONEY Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MON$TER MONEY, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: MON$TER MONEY
provider_slug: monstermoney-ai
slug: monstermoney-ai-domain-security
source_filename: monstermoney-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monstermoney.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:40:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: monstermoney.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monstermoney-ai/security/monstermoney-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Agents
- Referral Programs
- Affiliate Marketing
- Data Licensing
- MCP
- A2A
- Leaderboards
---
