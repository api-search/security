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
  domain: hemper.co
  spf: true
hosts:
- cert_expires: Feb 13 10:06:22 2027 GMT
  host: www.hemper.co
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hemper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hemper, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hemper
provider_slug: hemper
slug: hemper-domain-security
source_filename: hemper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hemper.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:06:22 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: hemper.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hemper/security/hemper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Cannabis
- Subscription
- Smoke Accessories
---
