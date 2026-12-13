---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: rahuldsarker.co
  spf: false
hosts:
- cert_expires: Jan  7 08:07:25 2027 GMT
  host: rahuldsarker.co
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: rahuldsarker-co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for rahuldsarker-co, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: rahuldsarker-co
provider_slug: rahuldsarker-co
slug: rahuldsarker-co-domain-security
source_filename: rahuldsarker-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rahuldsarker.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 08:07:25 2027 GMT\n  hsts: null\ndomains:\n- domain: rahuldsarker.co\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rahuldsarker-co/security/rahuldsarker-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
