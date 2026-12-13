---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: bigcartel.com
  spf: true
hosts:
- cert_expires: Jan 12 03:46:53 2027 GMT
  host: www.bigcartel.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Big Cartel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Big Cartel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Big Cartel
provider_slug: big-cartel
slug: big-cartel-domain-security
source_filename: big-cartel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bigcartel.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 03:46:53 2027 GMT\n  hsts: null\ndomains:\n- domain: bigcartel.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/big-cartel/security/big-cartel-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Creators
- Small Business
- Online Store
- Platform
---
