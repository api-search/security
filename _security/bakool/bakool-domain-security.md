---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: bakool.id
  spf: true
hosts:
- cert_expires: Mar  5 20:45:32 2027 GMT
  host: www.bakool.id
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bakool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bakool, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Bakool
provider_slug: bakool
slug: bakool-domain-security
source_filename: bakool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bakool.id\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:45:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bakool.id\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bakool/security/bakool-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Group Buying
- Fresh Produce
- Indonesia
- AgTech
---
