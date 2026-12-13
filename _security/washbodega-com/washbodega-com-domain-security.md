---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-28'
    index:
    - alpn:
      - h2
      - h3
      target: washbodega.com
    published: true
  dnssec: true
  domain: washbodega.com
  spf: true
hosts:
- cert_expires: Jan 23 04:43:45 2027 GMT
  host: washbodega.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wash Bodega Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wash Bodega, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Wash Bodega
provider_slug: washbodega-com
slug: washbodega-com-domain-security
source_filename: washbodega-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: washbodega.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:43:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: washbodega.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: true\n    index:\n    - target: washbodega.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/washbodega-com/security/washbodega-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Laundry
- Houston
- 24/7 Service
- Pickup and Delivery
- Commercial
---
