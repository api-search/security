---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: stellary.co
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 11:15:52 2027 GMT
  host: www.stellary.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 18 23:53:53 2027 GMT
  host: stellary.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 13 11:42:48 2027 GMT
  host: api.stellary.co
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
name: Stellary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stellary, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Stellary
provider_slug: stellary
slug: stellary-domain-security
source_filename: stellary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stellary.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 19 11:15:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: stellary.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 18 23:53:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.stellary.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:42:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stellary.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stellary/security/stellary-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC
tags:
- Project Management
- Productivity
- AI Agents
- Agent Orchestration
- MCP
- Remote MCP
- Developer Tools
- Software-as-a-Service
- Collaboration
---
