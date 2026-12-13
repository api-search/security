---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: taskman.london
  spf: true
hosts:
- cert_expires: Feb 17 21:33:02 2027 GMT
  host: taskman.london
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TaskMan of London Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TaskMan of London, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TaskMan of London
provider_slug: taskman-london
slug: taskman-london-domain-security
source_filename: taskman-london-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taskman.london\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 21:33:02 2027 GMT\n  hsts: false\ndomains:\n- domain: taskman.london\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskman-london/security/taskman-london-domain-security.yml
summary_line: TLSv1.3
tags:
- Handyman
- Home Services
- London
- Furniture Assembly
- Smart Home
---
