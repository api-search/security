---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: layabox.com
  spf: true
hosts:
- cert_expires: Jan  8 23:59:59 2027 GMT
  host: layabox.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Layabox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Layabox, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Layabox
provider_slug: layabox
slug: layabox-domain-security
source_filename: layabox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: layabox.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: layabox.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/layabox/security/layabox-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- Game Engine
- Metaverse
- 3D Graphics
- Development Tools
---
