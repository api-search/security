---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: magnetic3d.com
  spf: true
hosts:
- cert_expires: Mar 12 18:32:37 2027 GMT
  host: magnetic3d.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Magnetic 3D Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Magnetic 3D, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Magnetic 3D
provider_slug: magnetic-3d
slug: magnetic-3d-domain-security
source_filename: magnetic-3d-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: magnetic3d.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 18:32:37 2027 GMT\n  hsts: false\ndomains:\n- domain: magnetic3d.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magnetic-3d/security/magnetic-3d-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- 3D Displays
- Autostereoscopic Technology
- Digital Signage
- Healthcare
- Education
- Advertising
- Software Plugins
---
