---
description: ''
domains:
- caa: []
  dmarc: false
  dnssec: false
  domain: patlas.dev
  spf: false
hosts:
- cert_expires: Jan  8 03:08:57 2027 GMT
  host: patlas.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Patlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patlas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Patlas
provider_slug: patlas-dev
slug: patlas-dev-domain-security
source_filename: patlas-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patlas.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 03:08:57 2027 GMT\n  hsts: false\ndomains:\n- domain: patlas.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/patlas-dev/security/patlas-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Patents
- Search
- Prior Art
- Software-as-a-Service
---
