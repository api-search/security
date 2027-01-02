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
  domain: xiaomishu.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.xiaomishu.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Xiaomishu (订餐小秘书) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xiaomishu (订餐小秘书), probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Xiaomishu (订餐小秘书)
provider_slug: xiaomishu
slug: xiaomishu-domain-security
source_filename: xiaomishu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xiaomishu.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: xiaomishu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xiaomishu/security/xiaomishu-domain-security.yml
summary_line: DMARC
tags:
- Company
- Restaurant
- Reservations
- Dining
- Food
- Shanghai
- China
---
