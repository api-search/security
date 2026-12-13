---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: spiritcards.fun
  spf: true
hosts:
- cert_expires: Jan  3 16:32:12 2027 GMT
  host: spiritcards.fun
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: spiritcards-fun Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for spiritcards-fun, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: spiritcards-fun
provider_slug: spiritcards-fun
slug: spiritcards-fun-domain-security
source_filename: spiritcards-fun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spiritcards.fun\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 16:32:12 2027 GMT\n  hsts: null\ndomains:\n- domain: spiritcards.fun\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spiritcards-fun/security/spiritcards-fun-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
