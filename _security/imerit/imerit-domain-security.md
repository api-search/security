---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: true
  domain: imerit.ai
  spf: true
hosts:
- cert_expires: Jan 30 09:01:10 2027 GMT
  host: imerit.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: iMerit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iMerit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: iMerit
provider_slug: imerit
slug: imerit-domain-security
source_filename: imerit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imerit.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 09:01:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: imerit.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imerit/security/imerit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- Data Annotation
- Machine Learning
- Computer Vision
- Healthcare
---
