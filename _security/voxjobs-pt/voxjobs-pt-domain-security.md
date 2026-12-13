---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: voxjobs.pt
  spf: false
hosts:
- cert_expires: Feb 16 14:15:29 2027 GMT
  host: voxjobs.pt
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Voxjobs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voxjobs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Voxjobs
provider_slug: voxjobs-pt
slug: voxjobs-pt-domain-security
source_filename: voxjobs-pt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voxjobs.pt\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 14:15:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: voxjobs.pt\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voxjobs-pt/security/voxjobs-pt-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
