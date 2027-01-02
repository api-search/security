---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: togetherunified.com
  spf: true
hosts:
- cert_expires: Feb 16 19:05:46 2027 GMT
  host: togetherunified.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Togetherunified Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Togetherunified, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Togetherunified
provider_slug: togetherunified
slug: togetherunified-domain-security
source_filename: togetherunified-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: togetherunified.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:05:46 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: togetherunified.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/togetherunified/security/togetherunified-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Co-op
- Discounts
- Business
- Procurement
---
