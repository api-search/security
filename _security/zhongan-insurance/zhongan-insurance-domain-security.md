---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: zhongan.com
  spf: true
hosts:
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: www.zhongan.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: open.zhongan.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ZhongAn Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZhongAn Insurance, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ZhongAn Insurance
provider_slug: zhongan-insurance
slug: zhongan-insurance-domain-security
source_filename: zhongan-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zhongan.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: open.zhongan.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: zhongan.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zhongan-insurance/security/zhongan-insurance-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Fintech
- Insurance
- Insurtech
- Digital Insurance
- China
---
