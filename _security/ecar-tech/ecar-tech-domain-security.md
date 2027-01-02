---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: ecar-tech.com
  spf: true
hosts:
- cert_expires: Mar  6 04:23:53 2027 GMT
  host: ecar-tech.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ecar Tech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ecar Tech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ecar Tech
provider_slug: ecar-tech
slug: ecar-tech-domain-security
source_filename: ecar-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ecar-tech.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 04:23:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ecar-tech.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecar-tech/security/ecar-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Electric Vehicles
- Telematics
- Fleet Management
- Data Analytics
---
