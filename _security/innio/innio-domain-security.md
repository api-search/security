---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: innio.com
  spf: true
hosts:
- cert_expires: Jun 28 00:40:47 2027 GMT
  host: innio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Innio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Innio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Innio
provider_slug: innio
slug: innio-domain-security
source_filename: innio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: innio.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 28 00:40:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: innio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/innio/security/innio-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Energy
- Power Generation
- Sustainability
- Industrial
---
