---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: medithinq.com
  spf: true
hosts:
- cert_expires: Jan 27 15:31:19 2027 GMT
  host: medithinq.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MedithinQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MedithinQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: MedithinQ
provider_slug: medithinq
slug: medithinq-domain-security
source_filename: medithinq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: medithinq.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 27 15:31:19 2027 GMT\n  hsts: false\ndomains:\n- domain: medithinq.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medithinq/security/medithinq-domain-security.yml
summary_line: TLSv1.2
tags:
- 3D Visualization
- Surgical Imaging
- Microsurgery
- Robotic Surgery
- Surgical Navigation
---
