---
description: ''
domains:
- bimi: false
  caa:
  - alb-nhhkljun4f1ib6c07d.cn-hangzhou.alb.aliyuncsslb.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: tongdun.cn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xiaodun.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: tongdun.cn
  https: false
  https_record:
    present: false
- cert_expires: Feb 25 08:24:34 2027 GMT
  host: www.xiaodun.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tongdun Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tongdun, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Tongdun
provider_slug: tongdun
slug: tongdun-domain-security
source_filename: tongdun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tongdun.cn\n  https_record:\n    present: false\n  https: false\n- host: www.xiaodun.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:24:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tongdun.cn\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - alb-nhhkljun4f1ib6c07d.cn-hangzhou.alb.aliyuncsslb.com.\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: xiaodun.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tongdun/security/tongdun-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Risk Management
- Fraud Prevention
- Risk Control
- Financial Services
- Credit Risk
- Artificial Intelligence
- Decisioning
- RegTech
- China
---
