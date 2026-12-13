---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: true
  domain: pfx.ch
  spf: true
hosts:
- cert_expires: Jan 21 07:01:35 2027 GMT
  host: pfx.ch
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pfx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pfx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: pfx
provider_slug: pfx-ch
slug: pfx-ch-domain-security
source_filename: pfx-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pfx.ch\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:01:35 2027 GMT\n  hsts: false\ndomains:\n- domain: pfx.ch\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pfx-ch/security/pfx-ch-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Application
- Mobile
- Proffix
- CRM
---
