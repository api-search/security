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
  domain: budgetary.tools
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 14 02:57:47 2027 GMT
  host: budgetary.tools
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 18:26:02 2027 GMT
  host: api.budgetary.tools
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Budgetary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Budgetary, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Budgetary
provider_slug: budgetary-tools
slug: budgetary-tools-domain-security
source_filename: budgetary-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: budgetary.tools\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 02:57:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.budgetary.tools\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 18:26:02 2027 GMT\n  hsts: null\ndomains:\n- domain: budgetary.tools\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/budgetary-tools/security/budgetary-tools-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- AI Coding
- MCP Server
- Free Tier
---
