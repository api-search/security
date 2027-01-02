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
  domain: hotelogix.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
  - facebook
  - microsoft
hosts:
- cert_expires: May  5 10:49:20 2027 GMT
  host: www.hotelogix.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hotelogix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hotelogix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Hotelogix
provider_slug: hotelogix
slug: hotelogix-domain-security
source_filename: hotelogix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hotelogix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 10:49:20 2027 GMT\n  hsts: false\ndomains:\n- domain: hotelogix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - facebook\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hotelogix/security/hotelogix-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Hospitality
- Hotels
- Property Management System
- PMS
- Cloud PMS
- Hotel Software
- Channel Manager
- Booking Engine
- Reservations
- Front Desk
- Point-of-Sale
- Housekeeping
- Revenue Management
- OTA
- GDS
- Travel
- India
---
