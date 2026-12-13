---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: fivestars.com
  spf: true
hosts:
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: fivestars.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fivestars Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fivestars, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fivestars
provider_slug: fivestars
slug: fivestars-domain-security
source_filename: fivestars-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fivestars.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fivestars.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fivestars/security/fivestars-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Loyalty
- Rewards
- Payments
- Point-of-Sale
- Customer Engagement
- Marketing
- Small Business
- Loyalty & Incentives
---
