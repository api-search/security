---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pineapple-softworks.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: pineapple-softworks.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Japan Subsidies (補助金・助成金ナビ) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Japan Subsidies (補助金・助成金ナビ), probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Japan Subsidies (補助金・助成金ナビ)
provider_slug: pineapple-softworks-com
slug: pineapple-softworks-com-domain-security
source_filename: pineapple-softworks-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pineapple-softworks.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pineapple-softworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pineapple-softworks-com/security/pineapple-softworks-com-domain-security.yml
summary_line: DMARC
tags:
- Company
---
