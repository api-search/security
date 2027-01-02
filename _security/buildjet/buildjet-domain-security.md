---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: buildjet.com
  spf: true
hosts:
- cert_expires: Feb  4 02:01:56 2027 GMT
  host: buildjet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BuildJet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuildJet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BuildJet
provider_slug: buildjet
slug: buildjet-domain-security
source_filename: buildjet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buildjet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 02:01:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: buildjet.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buildjet/security/buildjet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
