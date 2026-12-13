---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: olympix.io
  spf: true
hosts:
- cert_expires: Feb 15 08:34:05 2027 GMT
  host: olympix.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Olympix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Olympix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Olympix
provider_slug: olympix
slug: olympix-domain-security
source_filename: olympix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: olympix.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:34:05 2027 GMT\n  hsts: false\ndomains:\n- domain: olympix.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/olympix/security/olympix-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
