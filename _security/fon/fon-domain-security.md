---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: fon.com
  spf: true
hosts:
- cert_expires: Feb 17 19:07:29 2027 GMT
  host: fon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Fon
provider_slug: fon
slug: fon-domain-security
source_filename: fon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:07:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fon/security/fon-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Wi-Fi
- Carrier Services
- Managed Service Providers
---
