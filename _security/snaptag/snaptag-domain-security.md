---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: snaptag.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 04:37:21 2027 GMT
  host: snaptag.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Snaptag Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snaptag, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Snaptag
provider_slug: snaptag
slug: snaptag-domain-security
source_filename: snaptag-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snaptag.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 04:37:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: snaptag.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snaptag/security/snaptag-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Asset Tracking
- Temperature Monitoring
- Indoor Zone Tracking
- IoT Sensors
- Supply Chain
- Logistics
- Healthcare
- Manufacturing
---
