---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: imagelayered.net
  spf: true
hosts:
- cert_expires: Mar  2 20:35:16 2027 GMT
  host: imagelayered.net
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: imagelayered.net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for imagelayered.net, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: imagelayered.net
provider_slug: imagelayered-net
slug: imagelayered-net-domain-security
source_filename: imagelayered-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imagelayered.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 20:35:16 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: imagelayered.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imagelayered-net/security/imagelayered-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Image Processing
- Design Tools
- Web Service
---
