---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: astralpoint.com
  spf: false
hosts:
- cert_expires: Feb  2 23:12:01 2027 GMT
  host: astralpoint.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Astral Point Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Astral Point, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Astral Point
provider_slug: astral-point
slug: astral-point-domain-security
source_filename: astral-point-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: astralpoint.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  2 23:12:01 2027 GMT\n  hsts: null\ndomains:\n- domain: astralpoint.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astral-point/security/astral-point-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
---
