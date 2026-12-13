---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: umlout.com
  spf: true
hosts:
- cert_expires: Feb 10 08:29:28 2027 GMT
  host: umlout.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Umlout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Umlout, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Umlout
provider_slug: umlout-com
slug: umlout-com-domain-security
source_filename: umlout-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: umlout.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:29:28 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: umlout.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/umlout-com/security/umlout-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Whiteboard
- Agile
- MCP Server
---
