---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: mainfactor.com
  spf: true
hosts:
- cert_expires: Mar  5 13:26:26 2027 GMT
  host: mainfactor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  5 09:22:09 2027 GMT
  host: www.mainfactor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mainfactor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mainfactor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mainfactor
provider_slug: mainfactor
slug: mainfactor-domain-security
source_filename: mainfactor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mainfactor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:26:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.mainfactor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 09:22:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mainfactor.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mainfactor/security/mainfactor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Direct to Consumer
- Music Industry
- Merchandising
---
