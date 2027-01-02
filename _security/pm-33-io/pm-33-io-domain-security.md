---
description: ''
domains:
- bimi: false
  caa:
  - vqsovpkq.up.railway.app.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: pm-33.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 16 23:52:21 2027 GMT
  host: pm-33.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DeepWind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DeepWind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: DeepWind
provider_slug: pm-33-io
slug: pm-33-io-domain-security
source_filename: pm-33-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pm-33.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:52:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pm-33.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - vqsovpkq.up.railway.app.\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pm-33-io/security/pm-33-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Product Management
- Artificial Intelligence
- MCP
- Roadmapping
- Prioritization
- Forecasting
- Agents
---
