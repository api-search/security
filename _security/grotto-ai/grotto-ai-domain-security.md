---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: false
  domain: grotto.ai
  spf: true
hosts:
- cert_expires: Sep 21 17:10:38 2026 GMT
  host: grotto.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Grotto AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Grotto AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Grotto AI
provider_slug: grotto-ai
slug: grotto-ai-domain-security
source_filename: grotto-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-08-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grotto.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Sep 21 17:10:38 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: grotto.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/grotto-ai/security/grotto-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Multifamily
- Leasing
- Sales Coaching
- PropTech
- Real Estate
- Conversation Intelligence
- Machine Learning
- Natural Language Processing
- Image Analysis
- Data Insights
---
