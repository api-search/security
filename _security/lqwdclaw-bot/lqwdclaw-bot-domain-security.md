---
api_specs:
- filename: lqwdclaw-bot-openapi-generated.yml
  format: yaml
  label: LQWDClaw API
  slug: lqwdclaw-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lqwdclaw-bot/openapi/_ae-authored/lqwdclaw-bot-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lqwdclaw.bot
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 04:59:47 2027 GMT
  host: lqwdclaw.bot
  hsts: false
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
- cert_expires: Feb 20 04:59:47 2027 GMT
  host: api.lqwdclaw.bot
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LQWDClaw Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LQWDClaw, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: LQWDClaw
provider_slug: lqwdclaw-bot
slug: lqwdclaw-bot-domain-security
source_filename: lqwdclaw-bot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lqwdclaw.bot\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:59:47 2027 GMT\n  hsts: false\n- host: api.lqwdclaw.bot\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:59:47 2027 GMT\n  hsts: false\ndomains:\n- domain: lqwdclaw.bot\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lqwdclaw-bot/security/lqwdclaw-bot-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Bitcoin
- Lightning
- Artificial Intelligence
- Open Source
---
