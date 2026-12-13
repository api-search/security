---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: profitero.com
  spf: true
hosts:
- cert_expires: Feb  7 10:39:07 2027 GMT
  host: www.profitero.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Profitero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Profitero, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Profitero
provider_slug: profitero
slug: profitero-domain-security
source_filename: profitero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.profitero.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 10:39:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: profitero.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/profitero/security/profitero-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Digital Shelf
- Retail Analytics
- Retail Media
- Consumer Brand
- Marketing Analytics
- Commerce Intelligence
- Publicis Groupe
---
