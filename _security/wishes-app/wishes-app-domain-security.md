---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wishes.app
  spf: true
hosts:
- cert_expires: Feb 19 02:16:55 2027 GMT
  host: wishes.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wishes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wishes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wishes
provider_slug: wishes-app
slug: wishes-app-domain-security
source_filename: wishes-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wishes.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:16:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wishes.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wishes-app/security/wishes-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Wishlist
- Gift Booking
- Secret Santa
- Birthday
- Wedding Registry
- Baby Registry
---
