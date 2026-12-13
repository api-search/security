---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: qpost.dev
  spf: true
hosts:
- cert_expires: Jan  7 08:58:34 2027 GMT
  host: qpost.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QPost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QPost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: QPost
provider_slug: qpost-dev
slug: qpost-dev-domain-security
source_filename: qpost-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qpost.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 08:58:34 2027 GMT\n  hsts: false\ndomains:\n- domain: qpost.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qpost-dev/security/qpost-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Video
- Social Media
- Automation
- MCP
---
