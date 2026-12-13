---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: prismix.dev
  spf: false
hosts:
- cert_expires: Jan 26 07:04:34 2027 GMT
  host: prismix.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prismix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prismix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Prismix
provider_slug: prismix-dev
slug: prismix-dev-domain-security
source_filename: prismix-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prismix.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 07:04:34 2027 GMT\n  hsts: false\ndomains:\n- domain: prismix.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prismix-dev/security/prismix-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Hub
- Status
- News
- MCP
---
