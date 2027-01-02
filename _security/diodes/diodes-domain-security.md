---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: diodes.com
  spf: true
hosts:
- cert_expires: Jan 15 04:02:01 2027 GMT
  host: diodes.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Diodes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Diodes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Diodes
provider_slug: diodes
slug: diodes-domain-security
source_filename: diodes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: diodes.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 04:02:01 2027 GMT\n  hsts: null\ndomains:\n- domain: diodes.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/diodes/security/diodes-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
