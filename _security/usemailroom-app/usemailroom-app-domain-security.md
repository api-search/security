---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usemailroom.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 13:31:28 2027 GMT
  host: usemailroom.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.usemailroom.app
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mailroom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mailroom, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Mailroom
provider_slug: usemailroom-app
slug: usemailroom-app-domain-security
source_filename: usemailroom-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usemailroom.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:31:28 2027 GMT\n  hsts: null\n- host: api.usemailroom.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: usemailroom.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usemailroom-app/security/usemailroom-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Email
- MCP
- IMAP
- Tool Calls
---
