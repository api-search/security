---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: getopen.com
  spf: true
hosts:
- cert_expires: Mar  3 07:48:13 2027 GMT
  host: www.getopen.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Open Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Open
provider_slug: getopen-com
slug: getopen-com-domain-security
source_filename: getopen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getopen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 07:48:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getopen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getopen-com/security/getopen-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Restaurants
- Online Ordering
- Ecommerce
- Loyalty
- Gift Cards
- Marketing
- Artificial Intelligence
---
