---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: infinitepay.io
  spf: true
hosts:
- cert_expires: Mar  8 04:47:44 2027 GMT
  host: infinitepay.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Infinitepay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infinitepay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Infinitepay
provider_slug: infinitepay
slug: infinitepay-domain-security
source_filename: infinitepay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: infinitepay.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:47:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: infinitepay.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infinitepay/security/infinitepay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fintech
- Payments
- Brazil
- Digital Banking
---
