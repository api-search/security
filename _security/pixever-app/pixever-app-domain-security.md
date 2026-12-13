---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pixever.app
  spf: false
hosts:
- cert_expires: Feb  7 20:27:58 2027 GMT
  host: pixever.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pixever Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pixever, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Pixever
provider_slug: pixever-app
slug: pixever-app-domain-security
source_filename: pixever-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pixever.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:27:58 2027 GMT\n  hsts: false\ndomains:\n- domain: pixever.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixever-app/security/pixever-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Photo Sharing
- Multimedia
- Free App
- Community
- Privacy
---
