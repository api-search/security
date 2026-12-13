---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: standoutmcp.io
  spf: true
hosts:
- cert_expires: Jan 12 21:29:32 2027 GMT
  host: standoutmcp.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Standout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Standout, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Standout
provider_slug: standoutmcp-io
slug: standoutmcp-io-domain-security
source_filename: standoutmcp-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: standoutmcp.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 21:29:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: standoutmcp.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/standoutmcp-io/security/standoutmcp-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- Web Design
- Auditing
- Automation
- Software-as-a-Service
- Client Sites
---
