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
  domain: highbeauty.com
  spf: true
hosts:
- cert_expires: Feb 26 20:10:19 2027 GMT
  host: highbeauty.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: High Beauty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for High Beauty, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: High Beauty
provider_slug: high-beauty
slug: high-beauty-domain-security
source_filename: high-beauty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: highbeauty.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:10:19 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: highbeauty.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/high-beauty/security/high-beauty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Beauty
- Skincare
- Hemp
- Vegan
- Clean Beauty
---
