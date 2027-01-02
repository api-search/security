---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: mediquitous.com
  spf: true
hosts:
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: mediquitous.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mediquitous Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mediquitous, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Mediquitous
provider_slug: mediquitous
slug: mediquitous-domain-security
source_filename: mediquitous-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mediquitous.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: mediquitous.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mediquitous/security/mediquitous-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- E-Commerce
- Marketplace
- Fashion
- Wellness
- Brand Builder
---
