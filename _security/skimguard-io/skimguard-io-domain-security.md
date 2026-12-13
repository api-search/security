---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: skimguard.io
  spf: true
hosts:
- cert_expires: Feb 16 10:51:03 2027 GMT
  host: skimguard.io
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: skimguard-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for skimguard-io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: skimguard-io
provider_slug: skimguard-io
slug: skimguard-io-domain-security
source_filename: skimguard-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skimguard.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:51:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: skimguard.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skimguard-io/security/skimguard-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
