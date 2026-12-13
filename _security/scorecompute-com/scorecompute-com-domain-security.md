---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scorecompute.com
  spf: false
hosts:
- cert_expires: Dec 29 06:45:11 2026 GMT
  host: scorecompute.com
  hsts: true
  hsts_max_age: 604800
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ScoreCompute Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScoreCompute, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ScoreCompute
provider_slug: scorecompute-com
slug: scorecompute-com-domain-security
source_filename: scorecompute-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scorecompute.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 06:45:11 2026 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: scorecompute.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scorecompute-com/security/scorecompute-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Scientific Computing
- MCP
- Rust
---
