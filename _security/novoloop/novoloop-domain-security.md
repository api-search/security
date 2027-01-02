---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: novoloop.com
  spf: true
hosts:
- cert_expires: Jan 27 14:50:18 2027 GMT
  host: www.novoloop.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Novoloop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Novoloop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Novoloop
provider_slug: novoloop
slug: novoloop-domain-security
source_filename: novoloop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.novoloop.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:50:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: novoloop.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/novoloop/security/novoloop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Sustainability
- Circular Economy
- Plastics Recycling
- Climate Tech
- Materials Innovation
---
