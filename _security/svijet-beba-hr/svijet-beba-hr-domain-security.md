---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: svijet-beba.hr
  spf: true
hosts:
- cert_expires: Jan 30 01:52:56 2027 GMT
  host: svijet-beba.hr
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Svijet Beba Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Svijet Beba, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Svijet Beba
provider_slug: svijet-beba-hr
slug: svijet-beba-hr-domain-security
source_filename: svijet-beba-hr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: svijet-beba.hr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:52:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: svijet-beba.hr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/svijet-beba-hr/security/svijet-beba-hr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Retail
- E-Commerce
- Baby Products
- Parenting
- Croatia
---
