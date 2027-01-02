---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: meizu.com
  spf: true
hosts:
- cert_expires: Jun 17 06:14:55 2027 GMT
  host: meizu.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Meizu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meizu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Meizu
provider_slug: meizu
slug: meizu-domain-security
source_filename: meizu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: meizu.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 06:14:55 2027 GMT\n  hsts: false\ndomains:\n- domain: meizu.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meizu/security/meizu-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Electronics
- Smartphones
- Consumer Tech
- China
---
