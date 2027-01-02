---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: morsemicro.com
  spf: true
hosts:
- cert_expires: Jul  1 07:31:56 2027 GMT
  host: morsemicro.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Morse Micro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Morse Micro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Morse Micro
provider_slug: morsemicro
slug: morsemicro-domain-security
source_filename: morsemicro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: morsemicro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 07:31:56 2027 GMT\n  hsts: false\ndomains:\n- domain: morsemicro.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/morsemicro/security/morsemicro-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Wi-Fi
- IoT
- Semiconductors
- HA Low
---
