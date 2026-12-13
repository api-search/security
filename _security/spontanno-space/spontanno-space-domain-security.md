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
  domain: spontanno.space
  spf: true
hosts:
- cert_expires: Jan  8 18:34:00 2027 GMT
  host: spontanno.space
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spontanno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spontanno, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Spontanno
provider_slug: spontanno-space
slug: spontanno-space-domain-security
source_filename: spontanno-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spontanno.space\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 18:34:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: spontanno.space\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spontanno-space/security/spontanno-space-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
