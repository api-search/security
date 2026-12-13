---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: prayerinhand.com
  spf: true
hosts:
- cert_expires: Jan  1 13:16:32 2027 GMT
  host: prayerinhand.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prayer in Hand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prayer in Hand, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prayer in Hand
provider_slug: prayerinhand-com
slug: prayerinhand-com-domain-security
source_filename: prayerinhand-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prayerinhand.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 13:16:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: prayerinhand.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prayerinhand-com/security/prayerinhand-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Catholic
- Prayer
- iOS
- Apple Watch
- Free
---
