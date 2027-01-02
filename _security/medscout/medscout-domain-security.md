---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: medscout.com
  spf: true
hosts:
- cert_expires: Jan 20 14:44:32 2027 GMT
  host: www.medscout.com
  hsts: true
  hsts_max_age: 631139040
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MedScout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MedScout, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: MedScout
provider_slug: medscout
slug: medscout-domain-security
source_filename: medscout-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.medscout.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 20 14:44:32 2027 GMT\n  hsts: true\n  hsts_max_age: 631139040\ndomains:\n- domain: medscout.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medscout/security/medscout-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- Healthcare
- Medical Tourism
- Patient Assistance
- Europe
---
