---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sportstracklive.com
  spf: true
hosts:
- cert_expires: Feb 23 12:17:43 2027 GMT
  host: sportstracklive.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SportsTrackLive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SportsTrackLive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SportsTrackLive
provider_slug: sportstracklive-com
slug: sportstracklive-com-domain-security
source_filename: sportstracklive-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sportstracklive.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 12:17:43 2027 GMT\n  hsts: false\ndomains:\n- domain: sportstracklive.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sportstracklive-com/security/sportstracklive-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Sports
- Tracking
- GPS
- Outdoor
---
