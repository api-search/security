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
  dnssec: false
  dnssec_validated: false
  domain: outfront.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- host: www.outfront.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OUTFRONT Media Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OUTFRONT Media, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OUTFRONT Media
provider_slug: outfront-media
slug: outfront-media-domain-security
source_filename: outfront-media-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.outfront.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: outfront.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/outfront-media/security/outfront-media-domain-security.yml
summary_line: DMARC
tags:
- Out-of-Home Advertising
- Digital Out Of Home
- Billboards
- Transit Advertising
- Programmatic Advertising
- Advertising
- Media
- REIT
---
