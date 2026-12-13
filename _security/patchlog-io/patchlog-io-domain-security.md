---
description: ''
domains:
- caa: []
  dmarc: false
  dnssec: false
  domain: patchlog.io
  spf: true
hosts:
- cert_expires: Jan 26 03:08:45 2027 GMT
  host: patchlog.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Patchlog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patchlog, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Patchlog
provider_slug: patchlog-io
slug: patchlog-io-domain-security
source_filename: patchlog-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patchlog.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:08:45 2027 GMT\n  hsts: false\ndomains:\n- domain: patchlog.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/patchlog-io/security/patchlog-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Changelog
- Widgets
- Integration
---
