---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: productsource.io
  spf: false
hosts:
- cert_expires: Jan  8 02:07:25 2027 GMT
  host: productsource.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ProductSource Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProductSource, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ProductSource
provider_slug: productsource-io
slug: productsource-io-domain-security
source_filename: productsource-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: productsource.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 02:07:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: productsource.io\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/productsource-io/security/productsource-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- E-Commerce
- Data API
- Retail
- Pricing
- Product Information
---
