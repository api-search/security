---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pragma.vision
  spf: true
hosts:
- cert_expires: Feb  7 08:51:00 2027 GMT
  host: pragma.vision
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pragma Vision Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pragma Vision, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pragma Vision
provider_slug: pragma-vision
slug: pragma-vision-domain-security
source_filename: pragma-vision-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pragma.vision\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 08:51:00 2027 GMT\n  hsts: false\ndomains:\n- domain: pragma.vision\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pragma-vision/security/pragma-vision-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Technology
- Observability
- Foresight
- Analytics
- Company
---
