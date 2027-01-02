---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: jswcement.in
  spf: true
hosts:
- cert_expires: Mar 20 07:51:04 2027 GMT
  host: jswcement.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jsw Cement Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jsw Cement, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jsw Cement
provider_slug: jsw-cement
slug: jsw-cement-domain-security
source_filename: jsw-cement-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jswcement.in\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 20 07:51:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jswcement.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jsw-cement/security/jsw-cement-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Cement
- Green
- Manufacturing
- Construction
- Sustainability
---
