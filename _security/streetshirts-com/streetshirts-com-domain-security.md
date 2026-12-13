---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: streetshirts.com
  spf: true
hosts:
- cert_expires: Jan  7 03:12:03 2027 GMT
  host: streetshirts.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Streetshirts Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Streetshirts Ltd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Streetshirts Ltd
provider_slug: streetshirts-com
slug: streetshirts-com-domain-security
source_filename: streetshirts-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: streetshirts.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 03:12:03 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: streetshirts.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streetshirts-com/security/streetshirts-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Custom Apparel
- Print on Demand
- United Kingdom
---
