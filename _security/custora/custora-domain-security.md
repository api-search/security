---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: custora.ai
  spf: true
hosts:
- cert_expires: Mar 24 02:18:58 2027 GMT
  host: custora.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Custora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Custora, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Custora
provider_slug: custora
slug: custora-domain-security
source_filename: custora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: custora.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 02:18:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: custora.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/custora/security/custora-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
