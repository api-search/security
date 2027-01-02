---
description: ''
domains:
- bimi: false
  caa:
  - 1663594555720867329.zga.globalconnetct.com.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: fxiaoke.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Apr 30 02:45:03 2027 GMT
  host: www.fxiaoke.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 30 02:45:03 2027 GMT
  host: developer.fxiaoke.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: open.fxiaoke.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fxiaoke Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fxiaoke, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Fxiaoke
provider_slug: fxiaoke
slug: fxiaoke-domain-security
source_filename: fxiaoke-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fxiaoke.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 02:45:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.fxiaoke.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 02:45:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: open.fxiaoke.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fxiaoke.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 1663594555720867329.zga.globalconnetct.com.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fxiaoke/security/fxiaoke-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Enterprise
- CRM
- Sales
- Marketing
- Customer Service
- Software-as-a-Service
- China
- Platform-as-a-Service
---
