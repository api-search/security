---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fenbeitong.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: www.fenbeitong.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.open.fenbeitong.com
  https: false
  https_record:
    present: false
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: open.fenbeitong.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fenbeitong Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fenbeitong, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Fenbeitong
provider_slug: fenbeitong
slug: fenbeitong-domain-security
source_filename: fenbeitong-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fenbeitong.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: false\n- host: docs.open.fenbeitong.com\n  https_record:\n    present: false\n  https: false\n- host: open.fenbeitong.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: fenbeitong.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fenbeitong/security/fenbeitong-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Fintech
- Spend Management
- Expense Management
- Corporate Travel
- Payments
- Procurement
- China
---
