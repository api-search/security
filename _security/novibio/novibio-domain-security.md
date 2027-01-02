---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: novibio.com
  spf: true
hosts:
- cert_expires: Jan 25 02:55:57 2027 GMT
  host: novibio.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Novibio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Novibio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Novibio
provider_slug: novibio
slug: novibio-domain-security
source_filename: novibio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: novibio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:55:57 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: novibio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/novibio/security/novibio-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Animal Nutrition
- Feed Additives
- Sustainable Agriculture
- Canadian
---
