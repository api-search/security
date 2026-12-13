---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tosheroon.com
  spf: true
hosts:
- cert_expires: Jan  3 05:24:27 2027 GMT
  host: tosheroon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tosheroon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tosheroon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tosheroon
provider_slug: tosheroon-com
slug: tosheroon-com-domain-security
source_filename: tosheroon-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tosheroon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 05:24:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tosheroon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tosheroon-com/security/tosheroon-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Price Tracking
- Artificial Intelligence
- Alerts
- Amazon
---
