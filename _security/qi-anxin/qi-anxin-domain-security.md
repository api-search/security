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
  domain: qianxin.com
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
- host: www.qianxin.com
  https: false
  https_record:
    present: false
- cert_expires: Mar  9 20:16:13 2027 GMT
  host: ti.qianxin.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: webapi.ti.qianxin.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qi Anxin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qi Anxin, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Qi Anxin
provider_slug: qi-anxin
slug: qi-anxin-domain-security
source_filename: qi-anxin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qianxin.com\n  https_record:\n    present: false\n  https: false\n- host: ti.qianxin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 20:16:13 2027 GMT\n  hsts: false\n- host: webapi.ti.qianxin.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: qianxin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qi-anxin/security/qi-anxin-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Security
- Cybersecurity
- Threat Intelligence
- Endpoint Security
- Network Security
- Vulnerability Management
- MCP
- China
---
