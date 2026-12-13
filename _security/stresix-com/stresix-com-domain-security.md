---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: stresix.com
  spf: false
hosts:
- cert_expires: Feb 22 19:36:05 2027 GMT
  host: stresix.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: stresix-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for stresix-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: stresix-com
provider_slug: stresix-com
slug: stresix-com-domain-security
source_filename: stresix-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stresix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 19:36:05 2027 GMT\n  hsts: false\ndomains:\n- domain: stresix.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stresix-com/security/stresix-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
