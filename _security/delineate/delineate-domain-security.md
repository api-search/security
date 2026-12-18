---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: delineate.pro
  spf: false
hosts:
- cert_expires: Feb 11 22:09:09 2027 GMT
  host: delineate.pro
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Delineate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delineate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Delineate
provider_slug: delineate
slug: delineate-domain-security
source_filename: delineate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: delineate.pro\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:09:09 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: delineate.pro\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/delineate/security/delineate-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Biopharma
- Life Sciences
- Artificial Intelligence
- Clinical Trials
- Data Extraction
- Drug Development
---
