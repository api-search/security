---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: ucoz.com
  spf: true
hosts:
- cert_expires: Feb 11 08:32:07 2027 GMT
  host: ucoz.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: uCoz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for uCoz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: uCoz
provider_slug: ucoz-com
slug: ucoz-com-domain-security
source_filename: ucoz-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ucoz.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 11 08:32:07 2027 GMT\n  hsts: false\ndomains:\n- domain: ucoz.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ucoz-com/security/ucoz-com-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Website Builder
- Software-as-a-Service
- E-Commerce
- Artificial Intelligence
- Multilingual
---
