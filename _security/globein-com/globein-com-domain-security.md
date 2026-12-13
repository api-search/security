---
description: ''
domains:
- caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: globein.com
  spf: true
hosts:
- cert_expires: Feb 20 16:57:25 2027 GMT
  host: shop.globein.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GlobeIn.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GlobeIn.com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GlobeIn.com
provider_slug: globein-com
slug: globein-com-domain-security
source_filename: globein-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shop.globein.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 16:57:25 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: globein.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/globein-com/security/globein-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Marketplace
- Artisans
- Sustainable
- Gifts
---
