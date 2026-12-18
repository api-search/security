---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: dimorder.com
  spf: true
hosts:
- cert_expires: May 18 23:59:59 2027 GMT
  host: www.dimorder.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DimOrder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DimOrder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: DimOrder
provider_slug: dimorder
slug: dimorder-domain-security
source_filename: dimorder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dimorder.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dimorder.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dimorder/security/dimorder-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Restaurants
- Point of Sale
- Food Delivery
- Ordering
- Hospitality
- Hong Kong
---
