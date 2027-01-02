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
  domain: bvicrewed.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 11:44:17 2027 GMT
  host: bvicrewed.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: www.bvicrewed.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BVI Crewed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BVI Crewed, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: BVI Crewed
provider_slug: bvicrewed-com
slug: bvicrewed-com-domain-security
source_filename: bvicrewed-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bvicrewed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:44:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.bvicrewed.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: bvicrewed.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bvicrewed-com/security/bvicrewed-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Yacht Charter
- Luxury Travel
- Caribbean
- BVI
- Sailing
---
