---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sponsorbook.io
  spf: true
hosts:
- cert_expires: Jan 18 02:06:01 2027 GMT
  host: sponsorbook.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sponsorbook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sponsorbook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sponsorbook
provider_slug: sponsorbook-io
slug: sponsorbook-io-domain-security
source_filename: sponsorbook-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sponsorbook.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 02:06:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sponsorbook.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sponsorbook-io/security/sponsorbook-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- YouTube
- Sponsorship
- Database
- Marketing
---
