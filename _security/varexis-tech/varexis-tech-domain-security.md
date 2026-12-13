---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: varexis.tech
  spf: true
hosts:
- cert_expires: Dec 31 14:19:58 2026 GMT
  host: varexis.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Varexis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Varexis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Varexis
provider_slug: varexis-tech
slug: varexis-tech-domain-security
source_filename: varexis-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: varexis.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 14:19:58 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: varexis.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/varexis-tech/security/varexis-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Evidence
- Technology
- Platform
- Security
---
