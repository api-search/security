---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: restaurantdepot.com
  spf: true
hosts:
- cert_expires: Jan 18 04:19:09 2027 GMT
  host: www.restaurantdepot.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Restaurant Depot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Restaurant Depot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Restaurant Depot
provider_slug: restaurant-depot
slug: restaurant-depot-domain-security
source_filename: restaurant-depot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.restaurantdepot.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 04:19:09 2027 GMT\n  hsts: false\ndomains:\n- domain: restaurantdepot.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/restaurant-depot/security/restaurant-depot-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Wholesale
- Food Service
- Membership
- Bulk
---
