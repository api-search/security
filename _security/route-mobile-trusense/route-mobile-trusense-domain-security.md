---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: rmlconnect.net
  spf: false
hosts:
- cert_expires: Jan 19 23:08:18 2027 GMT
  host: developer.rmlconnect.net
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Route Mobile / TruSense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Route Mobile / TruSense, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Route Mobile / TruSense
provider_slug: route-mobile-trusense
slug: route-mobile-trusense-domain-security
source_filename: route-mobile-trusense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.rmlconnect.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 23:08:18 2027 GMT\n  hsts: null\ndomains:\n- domain: rmlconnect.net\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/route-mobile-trusense/security/route-mobile-trusense-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- CPaaS
- Messaging
- Voice
- Email
- Verification
- Company
---
