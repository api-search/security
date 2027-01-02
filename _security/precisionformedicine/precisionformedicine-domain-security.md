---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: precisionformedicine.com
  spf: true
hosts:
- cert_expires: Feb 26 06:05:18 2027 GMT
  host: precisionformedicine.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Precision For Medicine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Precision For Medicine, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Precision For Medicine
provider_slug: precisionformedicine
slug: precisionformedicine-domain-security
source_filename: precisionformedicine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: precisionformedicine.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:05:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: precisionformedicine.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/precisionformedicine/security/precisionformedicine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Clinical Research
- CRO Services
- Biospecimens
- Regulatory Consulting
---
