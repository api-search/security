---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      target: www.thevibecompany.co
    published: true
  dnssec: true
  dnssec_validated: true
  domain: thevibecompany.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  1 20:33:31 2027 GMT
  host: thevibecompany.co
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
name: The Vibe Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Vibe Company, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: The Vibe Company
provider_slug: the-vibe-company
slug: the-vibe-company-domain-security
source_filename: the-vibe-company-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thevibecompany.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:33:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thevibecompany.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: www.thevibecompany.co\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/the-vibe-company/security/the-vibe-company-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- AI Agency
- AI Agents
- MCP
- A2A
- Agent Skills
- Consulting
- France
---
