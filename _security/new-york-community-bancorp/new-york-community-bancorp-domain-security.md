---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mynycb.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - cisco
  - microsoft
  - webex
hosts:
- host: www.mynycb.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: New York Community Bancorp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for New York Community Bancorp, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: New York Community Bancorp
provider_slug: new-york-community-bancorp
slug: new-york-community-bancorp-domain-security
source_filename: new-york-community-bancorp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mynycb.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mynycb.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - cisco\n  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/new-york-community-bancorp/security/new-york-community-bancorp-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Fortune 500
- Banking
- Financial Services
- Commercial Banking
- Mortgage
---
