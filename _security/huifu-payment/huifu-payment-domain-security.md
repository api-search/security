---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: huifu.com
  spf: true
hosts:
- cert_expires: Jan 31 23:59:59 2027 GMT
  host: huifu.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 汇付支付 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 汇付支付, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 汇付支付
provider_slug: huifu-payment
slug: huifu-payment-domain-security
source_filename: huifu-payment-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: huifu.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: huifu.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/huifu-payment/security/huifu-payment-domain-security.yml
summary_line: TLSv1.2
tags:
- Payments
- Fintech
- Digital Payments
- B2B
- Consumer
---
