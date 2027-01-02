---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: mcp.bluecraneworks.ca
    published: true
  dnssec: true
  dnssec_validated: true
  domain: bluecraneworks.ca
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 12 07:30:15 2027 GMT
  host: bluecraneworks.ca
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
name: Blue Crane Works Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blue Crane Works, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Blue Crane Works
provider_slug: bluecraneworks-ca
slug: bluecraneworks-ca-domain-security
source_filename: bluecraneworks-ca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bluecraneworks.ca\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:30:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bluecraneworks.ca\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.bluecraneworks.ca\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/bluecraneworks-ca/security/bluecraneworks-ca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Digital Agency
- Web Development
- Managed Service
- SEO
- AI Integration
---
