---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: ballysintralot.com
  spf: true
hosts:
- cert_expires: Jan 21 12:06:58 2027 GMT
  host: ballysintralot.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bally's Intralot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bally''s Intralot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bally's Intralot
provider_slug: bally-s-intralot
slug: bally-s-intralot-domain-security
source_filename: bally-s-intralot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ballysintralot.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 12:06:58 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: ballysintralot.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bally-s-intralot/security/bally-s-intralot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Lottery
- Gaming
- iGaming
- Sports Betting
- Gambling Technology
- Retail Terminals
---
