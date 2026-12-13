---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: digitalbrain.net
  spf: false
hosts:
- cert_expires: Jan 11 15:40:58 2027 GMT
  host: digitalbrain.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Digital Brain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Digital Brain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Digital Brain
provider_slug: digitalbrain
slug: digitalbrain-domain-security
source_filename: digitalbrain-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: digitalbrain.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 15:40:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: digitalbrain.net\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/digitalbrain/security/digitalbrain-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Web Design
- Mobile App
- Jacksonville
- Detroit
- Digital Agency
---
