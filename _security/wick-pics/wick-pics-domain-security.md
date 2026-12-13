---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wick.pics
  spf: false
hosts:
- cert_expires: Feb  8 12:32:25 2027 GMT
  host: wick.pics
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WICK.PICS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WICK.PICS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: WICK.PICS
provider_slug: wick-pics
slug: wick-pics-domain-security
source_filename: wick-pics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wick.pics\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:32:25 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: wick.pics\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wick-pics/security/wick-pics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Community
- Decentralized
- Pulse Chain
- Marketplace
- Gaming
---
