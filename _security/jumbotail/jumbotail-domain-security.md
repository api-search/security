---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: jumbotail.com
  spf: true
hosts:
- cert_expires: May  7 13:49:51 2027 GMT
  host: jumbotail.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jumbotail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jumbotail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Jumbotail
provider_slug: jumbotail
slug: jumbotail-domain-security
source_filename: jumbotail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jumbotail.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  7 13:49:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jumbotail.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jumbotail/security/jumbotail-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- B2B Marketplace
- Grocery
- Retail Platform
- India
- Supply Chain
---
