---
description: ''
domains:
- bimi: false
  caa:
  - ;; connection timed out; no servers could be reached
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: verdafresh.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: verdafresh.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VerdaFresh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VerdaFresh, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: VerdaFresh
provider_slug: verdafresh
slug: verdafresh-domain-security
source_filename: verdafresh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verdafresh.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: verdafresh.com\n  dnssec: false\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verdafresh/security/verdafresh-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Packaging
- Flexible Packaging
- Food Packaging
- Materials Science
- Barrier Coatings
- Recycling
- Sustainability
- Circular Economy
- Manufacturing
---
