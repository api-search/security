---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: stierproducts.com
  spf: true
hosts:
- cert_expires: Jan 17 14:27:21 2027 GMT
  host: stierproducts.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stier Products Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stier Products, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stier Products
provider_slug: stierproducts-com
slug: stierproducts-com-domain-security
source_filename: stierproducts-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stierproducts.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 14:27:21 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: stierproducts.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stierproducts-com/security/stierproducts-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Review
- Aggregator
- Consumer Products
- Rankings
- Tier Lists
---
