---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: apostrophe.com
  spf: true
hosts:
- cert_expires: Jun  3 00:18:01 2027 GMT
  host: apostrophe.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apostrophe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apostrophe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Apostrophe
provider_slug: apostrophe
slug: apostrophe-domain-security
source_filename: apostrophe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apostrophe.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  3 00:18:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apostrophe.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apostrophe/security/apostrophe-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Telehealth
- Dermatology
- Skincare
- Healthcare
- Direct to Consumer
- Acquired
---
