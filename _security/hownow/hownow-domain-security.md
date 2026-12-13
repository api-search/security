---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hownow.com
  spf: false
hosts:
- cert_expires: Feb 22 15:09:17 2027 GMT
  host: hownow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HowNow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HowNow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: HowNow
provider_slug: hownow
slug: hownow-domain-security
source_filename: hownow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hownow.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 15:09:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hownow.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hownow/security/hownow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Learning
- Upskilling
- Artificial Intelligence
- Enterprise
- Platform
---
