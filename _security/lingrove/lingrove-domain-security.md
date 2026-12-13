---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: ekoa.design
  spf: true
hosts:
- cert_expires: Jan 31 00:10:19 2027 GMT
  host: ekoa.design
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lingrove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lingrove, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lingrove
provider_slug: lingrove
slug: lingrove-domain-security
source_filename: lingrove-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ekoa.design\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:10:19 2027 GMT\n  hsts: false\ndomains:\n- domain: ekoa.design\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lingrove/security/lingrove-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Sustainable Materials
- Interior Design
- Wall Coverings
- Bio-based Products
---
