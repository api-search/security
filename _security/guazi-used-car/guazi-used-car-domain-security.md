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
  domain: guazi.com
  spf: true
hosts:
- cert_expires: Mar 31 02:31:16 2027 GMT
  host: www.guazi.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Guazi Used Car Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Guazi Used Car, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Guazi Used Car
provider_slug: guazi-used-car
slug: guazi-used-car-domain-security
source_filename: guazi-used-car-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.guazi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 02:31:16 2027 GMT\n  hsts: null\ndomains:\n- domain: guazi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guazi-used-car/security/guazi-used-car-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Marketplace
- Automotive
- E-Commerce
- China
---
