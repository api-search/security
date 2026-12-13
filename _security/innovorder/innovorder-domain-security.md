---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: innovorder.com
  spf: false
hosts:
- cert_expires: Feb 11 10:27:44 2027 GMT
  host: www.innovorder.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Innovorder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Innovorder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Innovorder
provider_slug: innovorder
slug: innovorder-domain-security
source_filename: innovorder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.innovorder.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:27:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: innovorder.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/innovorder/security/innovorder-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Restaurant Tech
- Point-of-Sale
- Digital Ordering
- Software-as-a-Service
---
