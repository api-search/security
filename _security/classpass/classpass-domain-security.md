---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: classpass.com
  spf: true
hosts:
- cert_expires: Feb  7 06:08:54 2027 GMT
  host: classpass.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  7 06:08:54 2027 GMT
  host: developers.classpass.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ClassPass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClassPass, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ClassPass
provider_slug: classpass
slug: classpass-domain-security
source_filename: classpass-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: classpass.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:08:54 2027 GMT\n  hsts: null\n- host: developers.classpass.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:08:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: classpass.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/classpass/security/classpass-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fitness
- Wellness
- Class Booking
- Marketplace
- Studio
- Gyms
- Scheduling
- Partner API
---
