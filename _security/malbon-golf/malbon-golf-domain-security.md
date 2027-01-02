---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: malbongolf.com
  spf: true
hosts:
- cert_expires: Feb 24 04:44:00 2027 GMT
  host: malbongolf.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Malbon Golf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Malbon Golf, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Malbon Golf
provider_slug: malbon-golf
slug: malbon-golf-domain-security
source_filename: malbon-golf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: malbongolf.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 04:44:00 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: malbongolf.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/malbon-golf/security/malbon-golf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Footwear
- Accessories
- Bags
- Membership
- Community
---
