---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: pressganey.com
  spf: true
hosts:
- cert_expires: Mar  9 11:21:56 2027 GMT
  host: pressganey.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Press Ganey Associates Inc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Press Ganey Associates Inc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Press Ganey Associates Inc
provider_slug: press-ganey-associates-inc
slug: press-ganey-associates-inc-domain-security
source_filename: press-ganey-associates-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pressganey.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:21:56 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: pressganey.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/press-ganey-associates-inc/security/press-ganey-associates-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Patient Experience
- Employee Experience
- Brand Experience
- Safety
- Quality
- Healthcare Analytics
- Consulting
---
