---
description: ''
domains:
- bimi: false
  caa:
  - idc-xy230ba230-bgp.wedoctort.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: guahao.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - microsoft
hosts:
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: guahao.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: guahao Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for guahao, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: guahao
provider_slug: guahao
slug: guahao-domain-security
source_filename: guahao-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: guahao.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: guahao.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - idc-xy230ba230-bgp.wedoctort.com.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guahao/security/guahao-domain-security.yml
summary_line: TLSv1.2 · DNSSEC
tags:
- Company
- Healthcare
- Digital Health
- Telehealth
- Appointment Booking
- China
- Internet Hospital
---
