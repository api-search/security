---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: lumen.bio
  spf: true
hosts:
- cert_expires: Feb 25 06:53:08 2027 GMT
  host: www.lumen.bio
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lumenbioscienceinc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lumenbioscienceinc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lumenbioscienceinc
provider_slug: lumenbioscienceinc
slug: lumenbioscienceinc-domain-security
source_filename: lumenbioscienceinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lumen.bio\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:53:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lumen.bio\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumenbioscienceinc/security/lumenbioscienceinc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Biotechnology
- Biologics
- Spirulina
- Oral Therapeutics
- Company
---
