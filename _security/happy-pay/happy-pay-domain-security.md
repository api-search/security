---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: happypay.co.za
  spf: true
hosts:
- cert_expires: Feb  1 00:16:53 2027 GMT
  host: www.happypay.co.za
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Happy Pay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Happy Pay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Happy Pay
provider_slug: happy-pay
slug: happy-pay-domain-security
source_filename: happy-pay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.happypay.co.za\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 00:16:53 2027 GMT\n  hsts: null\ndomains:\n- domain: happypay.co.za\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/happy-pay/security/happy-pay-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Fintech
- Payments
- Buy Now Pay Later
- Consumer Credit
- South Africa
- E-Commerce Checkout
---
