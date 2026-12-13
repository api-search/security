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
  domain: rovelle.sk
  spf: true
hosts:
- cert_expires: Feb 17 17:23:56 2027 GMT
  host: www.rovelle.sk
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ROVELLE Slovakia s.r.o Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ROVELLE Slovakia s.r.o, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ROVELLE Slovakia s.r.o
provider_slug: rovelle-slovakia-s-r-o
slug: rovelle-slovakia-s-r-o-domain-security
source_filename: rovelle-slovakia-s-r-o-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rovelle.sk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 17:23:56 2027 GMT\n  hsts: false\ndomains:\n- domain: rovelle.sk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rovelle-slovakia-s-r-o/security/rovelle-slovakia-s-r-o-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Industrial Cleaning
- Eco-friendly
- Slovakia
- Manufacturing
---
