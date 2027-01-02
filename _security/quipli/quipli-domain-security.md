---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quipli.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 17:53:33 2027 GMT
  host: quipli.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 02:34:34 2027 GMT
  host: www.quipli.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quipli Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quipli, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quipli
provider_slug: quipli
slug: quipli-domain-security
source_filename: quipli-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quipli.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 17:53:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.quipli.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 02:34:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quipli.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quipli/security/quipli-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Equipment Rental
- Software-as-a-Service
- Inventory
- Booking
- Dispatch
---
