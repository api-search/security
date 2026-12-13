---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: gatewatcher.com
  spf: true
hosts:
- cert_expires: Jan  3 15:44:13 2027 GMT
  host: www.gatewatcher.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gatewatcher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gatewatcher, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gatewatcher
provider_slug: gatewatcher
slug: gatewatcher-domain-security
source_filename: gatewatcher-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gatewatcher.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 15:44:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gatewatcher.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gatewatcher/security/gatewatcher-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Network-Detection
- Cybersecurity
- Enterprise
- Network Detection and Response
---
