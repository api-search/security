---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: growingio.com
  spf: true
hosts:
- cert_expires: Mar 20 07:41:21 2027 GMT
  host: www.growingio.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GrowingIO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GrowingIO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GrowingIO
provider_slug: growingio2
slug: growingio2-domain-security
source_filename: growingio2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.growingio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 07:41:21 2027 GMT\n  hsts: false\ndomains:\n- domain: growingio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/growingio2/security/growingio2-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Analytics
- Marketing
- Growth
- Data
- Platform
---
