---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: fgov.be
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 23:56:37 2027 GMT
  host: kbopub.economie.fgov.be
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 21:35:47 2027 GMT
  host: economie.fgov.be
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Crossroads Bank for Enterprises (CBE / KBO / BCE) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crossroads Bank for Enterprises (CBE / KBO / BCE), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Crossroads Bank for Enterprises (CBE / KBO / BCE)
provider_slug: kbopub-economie-fgov-be
slug: kbopub-economie-fgov-be-domain-security
source_filename: kbopub-economie-fgov-be-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kbopub.economie.fgov.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:56:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: economie.fgov.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 21:35:47 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: fgov.be\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kbopub-economie-fgov-be/security/kbopub-economie-fgov-be-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- Belgium
- Business Registry
- Open Data
- Company Data
---
