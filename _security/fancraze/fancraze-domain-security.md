---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fancraze.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 28 04:08:09 2027 GMT
  host: www.fancraze.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FanCraze Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FanCraze, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: FanCraze
provider_slug: fancraze
slug: fancraze-domain-security
source_filename: fancraze-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fancraze.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 04:08:09 2027 GMT\n  hsts: false\ndomains:\n- domain: fancraze.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fancraze/security/fancraze-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Consumer
- Cricket
- Sports
- Collectibles
- Fantasy Sports
- Gaming
- Digital Collectibles
- Trading
---
