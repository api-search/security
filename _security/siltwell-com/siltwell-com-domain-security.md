---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: siltwell.com
  spf: true
hosts:
- cert_expires: Jan 29 13:44:15 2027 GMT
  host: siltwell.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Siltwell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Siltwell, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Siltwell
provider_slug: siltwell-com
slug: siltwell-com-domain-security
source_filename: siltwell-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siltwell.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:44:15 2027 GMT\n  hsts: false\ndomains:\n- domain: siltwell.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siltwell-com/security/siltwell-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Gardening
- Planting
- Weather
- Mobile App
- Free Tier
---
