---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: zcontrol.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 21:59:20 2027 GMT
  host: www.zcontrol.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zcontrol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zcontrol, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Zcontrol
provider_slug: zcontrol
slug: zcontrol-domain-security
source_filename: zcontrol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zcontrol.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 21:59:20 2027 GMT\n  hsts: false\ndomains:\n- domain: zcontrol.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zcontrol/security/zcontrol-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- IoT
- Device Management
- Telemetry
- Cloud Platform
---
