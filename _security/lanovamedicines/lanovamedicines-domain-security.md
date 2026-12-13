---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: lanovamedicines.com
  spf: false
hosts:
- cert_expires: Dec 30 23:59:59 2026 GMT
  host: www.lanovamedicines.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lanovamedicines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lanovamedicines, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Lanovamedicines
provider_slug: lanovamedicines
slug: lanovamedicines-domain-security
source_filename: lanovamedicines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lanovamedicines.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 30 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lanovamedicines.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lanovamedicines/security/lanovamedicines-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Healthcare
- Pharmaceuticals
- Data
- Services
---
