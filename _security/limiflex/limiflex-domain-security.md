---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: limiflex.com
  spf: false
hosts:
- cert_expires: Feb 16 02:34:46 2027 GMT
  host: www.limiflex.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LimiFlex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LimiFlex, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: LimiFlex
provider_slug: limiflex
slug: limiflex-domain-security
source_filename: limiflex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.limiflex.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 02:34:46 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: limiflex.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/limiflex/security/limiflex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Medical Devices
- Spine Health
- FDA-Approved
- Minimally Invasive
- Healthcare
---
