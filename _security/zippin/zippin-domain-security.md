---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "www.digicert.com"
  - 0 iodef "mailto:security@getzippin.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getzippin.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 00:50:14 2027 GMT
  host: www.getzippin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 22:05:21 2027 GMT
  host: api.getzippin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zippin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zippin, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zippin
provider_slug: zippin
slug: zippin-domain-security
source_filename: zippin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getzippin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 00:50:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getzippin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:05:21 2027 GMT\n  hsts: null\ndomains:\n- domain: getzippin.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"www.digicert.com\"\n  - 0 iodef \"mailto:security@getzippin.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zippin/security/zippin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Retail
- Retail Technology
- Checkout-Free
- Cashierless
- Computer Vision
- Artificial Intelligence
- Machine Learning
- Point-of-Sale
- Payments
- Loyalty
- Inventory
- Sports Venues
- Airports
- Higher Education
---
