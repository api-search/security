---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: statis-tir.fr
  spf: true
hosts:
- cert_expires: Jan 31 08:39:31 2027 GMT
  host: statis-tir.fr
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Statis'tir Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Statis''tir, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Statis'tir
provider_slug: statis-tir-fr
slug: statis-tir-fr-domain-security
source_filename: statis-tir-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: statis-tir.fr\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 31 08:39:31 2027 GMT\n  hsts: false\ndomains:\n- domain: statis-tir.fr\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statis-tir-fr/security/statis-tir-fr-domain-security.yml
summary_line: TLSv1.2 · DNSSEC
tags:
- Shooting
- Sports
- France
- Competition Results
- Data Platform
---
