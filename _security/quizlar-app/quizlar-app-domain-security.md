---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: quizlar.app
  spf: true
hosts:
- cert_expires: Jan 25 10:30:30 2027 GMT
  host: quizlar.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quizlar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quizlar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quizlar
provider_slug: quizlar-app
slug: quizlar-app-domain-security
source_filename: quizlar-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quizlar.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:30:30 2027 GMT\n  hsts: false\ndomains:\n- domain: quizlar.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quizlar-app/security/quizlar-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- Artificial Intelligence
- Voice
- Study
- Productivity
---
