---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: gotyme.co.za
  spf: true
hosts:
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: gotyme.co.za
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GoTyme Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoTyme Bank, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GoTyme Bank
provider_slug: gotyme-co-za
slug: gotyme-co-za-domain-security
source_filename: gotyme-co-za-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gotyme.co.za\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gotyme.co.za\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gotyme-co-za/security/gotyme-co-za-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Bank
- Fintech
- South Africa
- Digital Bank
- Financial Services
---
