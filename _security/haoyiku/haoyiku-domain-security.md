---
description: ''
domains:
- bimi: false
  caa:
  - haoyiku.com.cn.a2.initkk.com.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: haoyiku.com.cn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: haoyiku.com.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: haoyiku Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for haoyiku, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: haoyiku
provider_slug: haoyiku
slug: haoyiku-domain-security
source_filename: haoyiku-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: haoyiku.com.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: haoyiku.com.cn\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - haoyiku.com.cn.a2.initkk.com.\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/haoyiku/security/haoyiku-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Social Commerce
- Retail
- Mobile App
- China
- Consumer
---
