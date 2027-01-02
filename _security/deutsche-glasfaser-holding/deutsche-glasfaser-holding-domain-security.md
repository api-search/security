---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: deutsche-glasfaser.de
  spf: true
hosts:
- cert_expires: Feb 18 12:09:01 2027 GMT
  host: deutsche-glasfaser.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Deutsche Glasfaser Holding Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deutsche Glasfaser Holding, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Deutsche Glasfaser Holding
provider_slug: deutsche-glasfaser-holding
slug: deutsche-glasfaser-holding-domain-security
source_filename: deutsche-glasfaser-holding-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deutsche-glasfaser.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 12:09:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: deutsche-glasfaser.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deutsche-glasfaser-holding/security/deutsche-glasfaser-holding-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telecommunications
- Fiber
- Broadband
- Germany
- Infrastructure
---
