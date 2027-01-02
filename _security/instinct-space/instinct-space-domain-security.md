---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: instinct-space.com
  spf: false
hosts:
- cert_expires: Jan 30 22:42:37 2027 GMT
  host: www.instinct-space.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Instinct Space Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Instinct Space, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Instinct Space
provider_slug: instinct-space
slug: instinct-space-domain-security
source_filename: instinct-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.instinct-space.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:42:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: instinct-space.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instinct-space/security/instinct-space-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
