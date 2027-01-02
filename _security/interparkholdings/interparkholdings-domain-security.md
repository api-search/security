---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: interparkholdings.com
  spf: false
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: interparkholdings.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Interparkholdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Interparkholdings, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Interparkholdings
provider_slug: interparkholdings
slug: interparkholdings-domain-security
source_filename: interparkholdings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: interparkholdings.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: interparkholdings.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/interparkholdings/security/interparkholdings-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- E-Commerce
- Ticketing
- Marketplace
---
