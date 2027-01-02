---
description: ''
domains:
- bimi: false
  caa:
  - 48ccba35a7cb43bdaf98e095f720d263.vip1.huaweicloudwaf.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: guokang.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Jan 24 23:59:59 2027 GMT
  host: guokang.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: guokang Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for guokang, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: guokang
provider_slug: guokang
slug: guokang-domain-security
source_filename: guokang-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: guokang.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: guokang.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 48ccba35a7cb43bdaf98e095f720d263.vip1.huaweicloudwaf.com.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guokang/security/guokang-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Health
- Healthcare
- Health Management
- Corporate Wellness
- Private Doctor
- China
---
