---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: fieldin.com
  spf: true
hosts:
- cert_expires: Feb 17 20:00:39 2027 GMT
  host: fieldin.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fieldin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fieldin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Fieldin
provider_slug: fieldin
slug: fieldin-domain-security
source_filename: fieldin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fieldin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:00:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fieldin.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fieldin/security/fieldin-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Smart Agriculture
- Crop-Management
- Farm Operations
- Equipment Monitoring
---
