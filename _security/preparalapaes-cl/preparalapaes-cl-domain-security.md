---
description: ''
domains:
- caa:
  - ;; connection timed out; no servers could be reached
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: preparalapaes.cl
  spf: false
hosts:
- cert_expires: Feb 13 14:03:21 2027 GMT
  host: preparalapaes.cl
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PRO Universitas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PRO Universitas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PRO Universitas
provider_slug: preparalapaes-cl
slug: preparalapaes-cl-domain-security
source_filename: preparalapaes-cl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: preparalapaes.cl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 14:03:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: preparalapaes.cl\n  dnssec: false\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/preparalapaes-cl/security/preparalapaes-cl-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
