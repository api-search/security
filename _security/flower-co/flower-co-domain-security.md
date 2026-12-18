---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: flowercompany.com
  spf: true
hosts:
- cert_expires: Jun 28 09:41:11 2027 GMT
  host: flowercompany.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FLOWER CO. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FLOWER CO., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FLOWER CO.
provider_slug: flower-co
slug: flower-co-domain-security
source_filename: flower-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flowercompany.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 09:41:11 2027 GMT\n  hsts: false\ndomains:\n- domain: flowercompany.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flower-co/security/flower-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cannabis
- Delivery
- E-Commerce
- Retail
- San Francisco Bay Area
- Y Combinator
---
