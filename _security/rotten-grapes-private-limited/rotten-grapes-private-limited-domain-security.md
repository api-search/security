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
  dnssec: false
  dnssec_validated: false
  domain: rottengrapes.tech
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 10:25:34 2027 GMT
  host: rottengrapes.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rotten Grapes Private Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rotten Grapes Private Limited, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rotten Grapes Private Limited
provider_slug: rotten-grapes-private-limited
slug: rotten-grapes-private-limited-domain-security
source_filename: rotten-grapes-private-limited-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rottengrapes.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 10:25:34 2027 GMT\n  hsts: false\ndomains:\n- domain: rottengrapes.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rotten-grapes-private-limited/security/rotten-grapes-private-limited-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Geospatial
- Consulting
- Open Source
- Artificial Intelligence
---
