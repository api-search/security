---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: quizforge.ai
  spf: true
hosts:
- cert_expires: Jan 12 13:59:53 2027 GMT
  host: quizforge.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QuizForge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuizForge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: QuizForge
provider_slug: quizforge-ai
slug: quizforge-ai-domain-security
source_filename: quizforge-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quizforge.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 13:59:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quizforge.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quizforge-ai/security/quizforge-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Certification
- Artificial Intelligence
- Practice Tests
- Learning
---
