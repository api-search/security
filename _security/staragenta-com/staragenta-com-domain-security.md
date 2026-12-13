---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: staragenta.com
  spf: true
hosts:
- cert_expires: Feb 22 23:25:30 2027 GMT
  host: staragenta.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StarAgenta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StarAgenta, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: StarAgenta
provider_slug: staragenta-com
slug: staragenta-com-domain-security
source_filename: staragenta-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: staragenta.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:25:30 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: staragenta.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/staragenta-com/security/staragenta-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Social Network
- Community
- Platform
---
