---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: daisytuner.com
  spf: true
hosts:
- cert_expires: Feb 10 13:43:29 2027 GMT
  host: daisytuner.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 13:43:29 2027 GMT
  host: api.daisytuner.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Daisytuner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Daisytuner, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Daisytuner
provider_slug: daisytuner
slug: daisytuner-domain-security
source_filename: daisytuner-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: daisytuner.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:43:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.daisytuner.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:43:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: daisytuner.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/daisytuner/security/daisytuner-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Compilers
- Performance Optimization
- High Performance Computing
- AI Inference
- GPU
- Machine Learning
- Open Source
---
