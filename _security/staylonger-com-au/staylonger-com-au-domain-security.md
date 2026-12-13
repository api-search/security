---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: staylonger.com.au
  spf: true
hosts:
- cert_expires: Jan  5 17:07:12 2027 GMT
  host: staylonger.com.au
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Staylonger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Staylonger, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Staylonger
provider_slug: staylonger-com-au
slug: staylonger-com-au-domain-security
source_filename: staylonger-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: staylonger.com.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 17:07:12 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: staylonger.com.au\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/staylonger-com-au/security/staylonger-com-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Extended-Stay
- Real Estate
- Australia
- Furnished Homes
- AI Integration
---
