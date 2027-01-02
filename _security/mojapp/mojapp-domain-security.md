---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: mojapp.in
  spf: true
hosts:
- cert_expires: Feb 13 07:42:50 2027 GMT
  host: mojapp.in
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mojapp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mojapp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Mojapp
provider_slug: mojapp
slug: mojapp-domain-security
source_filename: mojapp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mojapp.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:42:50 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: mojapp.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mojapp/security/mojapp-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
