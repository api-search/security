---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: go.jp
  spf: false
hosts:
- cert_expires: May  2 01:18:39 2027 GMT
  host: www.mext.go.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ministry of Education, Culture, Sports, Science and Technology (MEXT) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ministry of Education, Culture, Sports, Science and Technology (MEXT), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Ministry of Education, Culture, Sports, Science and Technology (MEXT)
provider_slug: mext
slug: mext-domain-security
source_filename: mext-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mext.go.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 01:18:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: go.jp\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mext/security/mext-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
