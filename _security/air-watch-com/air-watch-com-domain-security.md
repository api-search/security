---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: air-watch.com
  spf: true
hosts:
- cert_expires: Mar  4 12:18:53 2027 GMT
  host: www.air-watch.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AirWatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AirWatch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AirWatch
provider_slug: air-watch-com
slug: air-watch-com-domain-security
source_filename: air-watch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.air-watch.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:18:53 2027 GMT\n  hsts: null\ndomains:\n- domain: air-watch.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/air-watch-com/security/air-watch-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Unified Endpoint Management
- Digital Employee Experience
- Security
- Virtual Desktops
- Cloud-Native
- IT Automation
---
