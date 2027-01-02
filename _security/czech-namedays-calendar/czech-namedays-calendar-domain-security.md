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
  domain: adresa.info
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Jan 18 18:29:07 2027 GMT
  host: svatky.adresa.info
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Czech Namedays Calendar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Czech Namedays Calendar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: Czech Namedays Calendar
provider_slug: czech-namedays-calendar
slug: czech-namedays-calendar-domain-security
source_filename: czech-namedays-calendar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: svatky.adresa.info\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 18:29:07 2027 GMT\n  hsts: null\ndomains:\n- domain: adresa.info\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/czech-namedays-calendar/security/czech-namedays-calendar-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Calendar
- Public APIs
---
