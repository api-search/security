---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: mybuddy.ai
  spf: false
hosts:
- cert_expires: Mar  2 14:23:07 2027 GMT
  host: mybuddy.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MyBuddy.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyBuddy.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: MyBuddy.ai
provider_slug: mybuddy-ai
slug: mybuddy-ai-domain-security
source_filename: mybuddy-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mybuddy.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:23:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mybuddy.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mybuddy-ai/security/mybuddy-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Education
- Artificial Intelligence
- Language Learning
- Children
---
