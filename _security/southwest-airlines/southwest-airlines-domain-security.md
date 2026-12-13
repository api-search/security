---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: southwest.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: southwestwifi.com
  spf: false
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: www.southwest.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  4 22:28:59 2027 GMT
  host: getconnected.southwestwifi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Southwest Airlines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Southwest Airlines, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Southwest Airlines
provider_slug: southwest-airlines
slug: southwest-airlines-domain-security
source_filename: southwest-airlines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.southwest.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: getconnected.southwestwifi.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  4 22:28:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: southwest.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: southwestwifi.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/southwest-airlines/security/southwest-airlines-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Airlines
- Aviation
- Travel
- Low Cost
- Customer Service
- Loyalty
---
