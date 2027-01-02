---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blaze.today
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - openai
hosts:
- cert_expires: Mar 14 23:07:10 2027 GMT
  host: blaze.today
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Text Blaze Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Text Blaze, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Text Blaze
provider_slug: text-blaze
slug: text-blaze-domain-security
source_filename: text-blaze-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blaze.today\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:07:10 2027 GMT\n  hsts: false\ndomains:\n- domain: blaze.today\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/text-blaze/security/text-blaze-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Snippets
- Templates
- Productivity
- Chrome Extension
- Automation
- Team Collaboration
- Text Expansion
- MCP client
---
