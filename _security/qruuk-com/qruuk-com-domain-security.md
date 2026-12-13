---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: qruuk.com
  spf: true
hosts:
- cert_expires: Dec 29 09:50:15 2026 GMT
  host: qruuk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Qruuk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qruuk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Qruuk
provider_slug: qruuk-com
slug: qruuk-com-domain-security
source_filename: qruuk-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qruuk.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 09:50:15 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: qruuk.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qruuk-com/security/qruuk-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Small Business
- Mobile Checkout
- QR Payments
- Estonia
- Software-as-a-Service
---
