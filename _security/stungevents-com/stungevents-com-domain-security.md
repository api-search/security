---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: stungevents.com
  spf: true
hosts:
- cert_expires: Jan 28 07:56:08 2027 GMT
  host: stungevents.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Svents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Svents, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Svents
provider_slug: stungevents-com
slug: stungevents-com-domain-security
source_filename: stungevents-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stungevents.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:56:08 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: stungevents.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stungevents-com/security/stungevents-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Entertainment
- Event
- Publication
- Live Data
- Media
---
