---
description: ''
domains:
- caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: blender.org
  spf: true
hosts:
- cert_expires: Jan 16 04:19:37 2027 GMT
  host: www.blender.org
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  2 08:13:40 2027 GMT
  host: docs.blender.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 18 16:07:17 2027 GMT
  host: extensions.blender.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blender Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blender, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Blender
provider_slug: blender
slug: blender-domain-security
source_filename: blender-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blender.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 04:19:37 2027 GMT\n  hsts: null\n- host: docs.blender.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 08:13:40 2027 GMT\n  hsts: false\n- host: extensions.blender.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 16:07:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: blender.org\n  dnssec: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blender/security/blender-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- 3D
- Animation
- Game Development
- Modeling
- Open Source
- Python
- Rendering
- VFX
---
