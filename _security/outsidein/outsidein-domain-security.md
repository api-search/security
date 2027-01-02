---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@yahooinc.com"
  - 0 issue ";"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: outside.in
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: outside.in
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Outside.in Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Outside.in, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Outside.in
provider_slug: outsidein
slug: outsidein-domain-security
source_filename: outsidein-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: outside.in\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: outside.in\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@yahooinc.com\"\n  - 0 issue \";\"\n  spf: false\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/outsidein/security/outsidein-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Defunct
- Hyperlocal
- News Aggregation
- Local News
- Geolocation
---
