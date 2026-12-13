---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: uniwire.sh
  spf: true
hosts:
- cert_expires: Jan 10 12:39:54 2027 GMT
  host: uniwire.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: uniwire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for uniwire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: uniwire
provider_slug: uniwire-sh
slug: uniwire-sh-domain-security
source_filename: uniwire-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uniwire.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 12:39:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uniwire.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uniwire-sh/security/uniwire-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Electrical diagrams
- Open Standard
- JSON Schema
- Python Library
- Viewer
- Compliance Checks
- Bill of Materials
---
