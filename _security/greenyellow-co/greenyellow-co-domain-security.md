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
  domain: greenyellow.co.th
  spf: true
hosts:
- cert_expires: Apr 23 06:37:41 2027 GMT
  host: greenyellow.co.th
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Greenyellow Co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Greenyellow Co, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Greenyellow Co
provider_slug: greenyellow-co
slug: greenyellow-co-domain-security
source_filename: greenyellow-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: greenyellow.co.th\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 06:37:41 2027 GMT\n  hsts: false\ndomains:\n- domain: greenyellow.co.th\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greenyellow-co/security/greenyellow-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Energy
- Solar
- Thailand
- Renewables
---
