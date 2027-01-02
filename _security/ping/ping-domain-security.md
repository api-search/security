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
  domain: pingxx.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 20 23:59:59 2027 GMT
  host: www.pingxx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: docs.pingxx.com
  https: false
  https_record:
    present: false
- cert_expires: Jun 20 23:59:59 2027 GMT
  host: api.pingxx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ping++ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ping++, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ping++
provider_slug: ping
slug: ping-domain-security
source_filename: ping-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pingxx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 20 23:59:59 2027 GMT\n  hsts: null\n- host: docs.pingxx.com\n  https_record:\n    present: false\n  https: false\n- host: api.pingxx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: pingxx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ping/security/ping-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Payments
- Aggregated Payment
- Fintech
- Payment Gateway
- Split Settlement
- WeChat Pay
- Alipay
- Union Pay
- China
- Payouts
---
