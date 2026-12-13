---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: tgget.io
  spf: true
hosts:
- cert_expires: Feb 21 14:19:19 2027 GMT
  host: tgget.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TGGET Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TGGET, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: TGGET
provider_slug: tgget-io
slug: tgget-io-domain-security
source_filename: tgget-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tgget.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 14:19:19 2027 GMT\n  hsts: false\ndomains:\n- domain: tgget.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tgget-io/security/tgget-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Niche Research
- Startup Tools
- Market Analysis
---
