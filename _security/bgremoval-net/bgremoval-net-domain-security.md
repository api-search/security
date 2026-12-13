---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: bgremoval.net
  spf: true
hosts:
- cert_expires: Feb 24 09:06:42 2027 GMT
  host: bgremoval.net
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BGRemoval Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BGRemoval, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BGRemoval
provider_slug: bgremoval-net
slug: bgremoval-net-domain-security
source_filename: bgremoval-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bgremoval.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 09:06:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: bgremoval.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bgremoval-net/security/bgremoval-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Background Removal
- Image Processing
- Artificial Intelligence
- Software-as-a-Service
---
