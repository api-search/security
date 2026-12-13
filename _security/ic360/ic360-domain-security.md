---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: ic360.com
  spf: true
hosts:
- cert_expires: Jan 27 05:15:59 2027 GMT
  host: www.ic360.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IC360 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IC360, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IC360
provider_slug: ic360
slug: ic360-domain-security
source_filename: ic360-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ic360.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:15:59 2027 GMT\n  hsts: false\ndomains:\n- domain: ic360.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ic360/security/ic360-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Digital Agency
- Web Design
- E-Commerce
- Expression Engine
---
