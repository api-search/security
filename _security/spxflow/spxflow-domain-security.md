---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: ittflowtechnologies.com
  spf: false
hosts:
- cert_expires: Jan 21 16:30:55 2027 GMT
  host: ittflowtechnologies.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SPX FLOW Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SPX FLOW, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SPX FLOW
provider_slug: spxflow
slug: spxflow-domain-security
source_filename: spxflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ittflowtechnologies.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 16:30:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ittflowtechnologies.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spxflow/security/spxflow-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Process Equipment
- Food and Beverage
- Pharmaceuticals
- Chemicals
- Marine
---
