---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: viddler.com
  spf: true
hosts:
- cert_expires: Jan 22 21:17:46 2027 GMT
  host: viddler.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Viddler Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Viddler, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Viddler
provider_slug: viddler-com
slug: viddler-com-domain-security
source_filename: viddler-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: viddler.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 21:17:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: viddler.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/viddler-com/security/viddler-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Video Hosting
- Software-as-a-Service
- Private
- Analytics
---
