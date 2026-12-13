---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: true
  domain: id5.io
  spf: true
hosts:
- cert_expires: Jan 30 03:21:22 2027 GMT
  host: id5.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Id5 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Id5, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Id5
provider_slug: id5
slug: id5-domain-security
source_filename: id5-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: id5.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:21:22 2027 GMT\n  hsts: false\ndomains:\n- domain: id5.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/id5/security/id5-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Advertising
- Identity
- Privacy
- AdTech
- Marketing
---
