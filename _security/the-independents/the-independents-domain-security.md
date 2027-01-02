---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: the-independents.com
  spf: true
hosts:
- cert_expires: Mar  2 14:11:24 2027 GMT
  host: the-independents.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Independents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Independents, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Independents
provider_slug: the-independents
slug: the-independents-domain-security
source_filename: the-independents-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: the-independents.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:11:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: the-independents.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-independents/security/the-independents-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing
- Agency
- Luxury
- Lifestyle
---
