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
  domain: excite.co.jp
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
hosts:
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: www.excite.co.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Excite Japan Co., Ltd. (JASDAQ:3754) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Excite Japan Co., Ltd. (JASDAQ:3754), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Excite Japan Co., Ltd. (JASDAQ:3754)
provider_slug: excite-japan-co-ltd-jasdaq-3754
slug: excite-japan-co-ltd-jasdaq-3754-domain-security
source_filename: excite-japan-co-ltd-jasdaq-3754-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.excite.co.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: excite.co.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/excite-japan-co-ltd-jasdaq-3754/security/excite-japan-co-ltd-jasdaq-3754-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Japan
- Internet Media
- Web Portal
- Search
- Blogging
- Broadband
- ISP
- Translation
- Software-as-a-Service
---
