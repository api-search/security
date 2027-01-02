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
  domain: credosemi.com
  spf: true
hosts:
- cert_expires: Feb 23 13:13:05 2027 GMT
  host: credosemi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Credo Technology Group Holding Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Credo Technology Group Holding Ltd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Credo Technology Group Holding Ltd
provider_slug: credo-technology-group-holding-ltd
slug: credo-technology-group-holding-ltd-domain-security
source_filename: credo-technology-group-holding-ltd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: credosemi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 13:13:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: credosemi.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/credo-technology-group-holding-ltd/security/credo-technology-group-holding-ltd-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Semiconductors
- Optical Interconnect
- AI Infrastructure
- Data Center
---
