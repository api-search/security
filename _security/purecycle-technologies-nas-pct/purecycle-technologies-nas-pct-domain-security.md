---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: purecycle.com
  spf: true
hosts:
- cert_expires: Feb 11 12:40:39 2027 GMT
  host: purecycle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Purecycle Technologies Nas Pct Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Purecycle Technologies Nas Pct, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Purecycle Technologies Nas Pct
provider_slug: purecycle-technologies-nas-pct
slug: purecycle-technologies-nas-pct-domain-security
source_filename: purecycle-technologies-nas-pct-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: purecycle.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:40:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: purecycle.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/purecycle-technologies-nas-pct/security/purecycle-technologies-nas-pct-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sustainable
- Plastics
- Recycling
- Cleantech
- Technology
---
