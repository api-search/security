---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: 3dlook.ai
  spf: false
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: 3dlook.me
  spf: true
hosts:
- cert_expires: Feb 15 04:25:32 2027 GMT
  host: 3dlook.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 11:51:51 2027 GMT
  host: saia.3dlook.me
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: docs.fitxpress.3dlook.me
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 3DLOOK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 3DLOOK, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: 3DLOOK
provider_slug: 3d-look
slug: 3d-look-domain-security
source_filename: 3d-look-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 3dlook.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:25:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: saia.3dlook.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:51:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.fitxpress.3dlook.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: 3dlook.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: 3dlook.me\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/3d-look/security/3d-look-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Body Measurement
- Computer Vision
- Artificial Intelligence
- Apparel
- Fashion Technology
- Health and Fitness
- Sizing
- 3D Body Scanning
- SDK
---
