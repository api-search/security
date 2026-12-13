---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vividads.com.au
  spf: true
hosts:
- cert_expires: Feb 25 13:13:03 2027 GMT
  host: vividads.com.au
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vivid Ads Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vivid Ads, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vivid Ads
provider_slug: vividads-com-au
slug: vividads-com-au-domain-security
source_filename: vividads-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vividads.com.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:13:03 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: vividads.com.au\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vividads-com-au/security/vividads-com-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Signage
- Printing
- Custom Signs
- Australia
- E-Commerce
---
