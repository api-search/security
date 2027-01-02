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
  dnssec: false
  dnssec_validated: false
  domain: inksoft.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 13:03:55 2027 GMT
  host: www.inksoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 20:05:12 2027 GMT
  host: demo.inksoft.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 00:01:56 2027 GMT
  host: stores.inksoft.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: InkSoft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InkSoft, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: InkSoft
provider_slug: inksoft
slug: inksoft-domain-security
source_filename: inksoft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inksoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:03:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: demo.inksoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:05:12 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: stores.inksoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 00:01:56 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: inksoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inksoft/security/inksoft-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Custom Apparel
- E-Commerce
- Online Store
- Print Shop
- Design Studio
- Screen Printing
- Product Catalog
---
