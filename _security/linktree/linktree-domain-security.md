---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: linktr.ee
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - dropbox
  - facebook
  - google
  - microsoft
  - openai
  - slack
  - stripe
  - zoom
hosts:
- cert_expires: Jan 26 00:43:27 2027 GMT
  host: linktr.ee
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 22 12:48:48 2027 GMT
  host: mcp.linktr.ee
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 19 14:09:46 2027 GMT
  host: arbor.linktr.ee
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Linktree Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Linktree, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Linktree
provider_slug: linktree
slug: linktree-domain-security
source_filename: linktree-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linktr.ee\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 26 00:43:27 2027 GMT\n  hsts: false\n- host: mcp.linktr.ee\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 22 12:48:48 2027 GMT\n  hsts: null\n- host: arbor.linktr.ee\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:09:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: linktr.ee\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linktree/security/linktree-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Media
- Link-in-bio
- Creator Economy
- Social Media
- Marketing
- Analytics
- MCP
- Agents
- Developer Tools
- Australia
---
