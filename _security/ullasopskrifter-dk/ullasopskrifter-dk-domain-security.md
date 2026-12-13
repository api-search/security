---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: ullasopskrifter.dk
  spf: false
hosts:
- cert_expires: Feb 23 07:57:28 2027 GMT
  host: ullasopskrifter.dk
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ullas Opskrifter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ullas Opskrifter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Ullas Opskrifter
provider_slug: ullasopskrifter-dk
slug: ullasopskrifter-dk-domain-security
source_filename: ullasopskrifter-dk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ullasopskrifter.dk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:57:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ullasopskrifter.dk\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ullasopskrifter-dk/security/ullasopskrifter-dk-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Recipes
- Cooking
- Education
- Denmark
---
