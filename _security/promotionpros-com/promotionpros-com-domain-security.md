---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: promotionpros.com
  spf: true
hosts:
- cert_expires: Jan 30 10:01:02 2027 GMT
  host: promotionpros.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Promotion Pros Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Promotion Pros, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Promotion Pros
provider_slug: promotionpros-com
slug: promotionpros-com-domain-security
source_filename: promotionpros-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: promotionpros.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 10:01:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: promotionpros.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/promotionpros-com/security/promotionpros-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Promotional Products
- Branded Merchandise
- E-Commerce
- Custom Apparel
---
