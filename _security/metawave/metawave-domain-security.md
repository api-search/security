---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: metawave.io
  spf: true
hosts:
- cert_expires: Jan 28 22:48:40 2027 GMT
  host: www.metawave.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Metawave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Metawave, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Metawave
provider_slug: metawave
slug: metawave-domain-security
source_filename: metawave-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.metawave.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:48:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: metawave.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metawave/security/metawave-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Consultancy
- Technology
- Business-Strategy
- Innovation
---
