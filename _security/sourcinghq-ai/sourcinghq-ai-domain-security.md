---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: sourcinghq.ai
  spf: true
hosts:
- cert_expires: Feb  6 20:10:48 2027 GMT
  host: sourcinghq.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SourcingHQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SourcingHQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SourcingHQ
provider_slug: sourcinghq-ai
slug: sourcinghq-ai-domain-security
source_filename: sourcinghq-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sourcinghq.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 20:10:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sourcinghq.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sourcinghq-ai/security/sourcinghq-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Procurement
- RFQ
- Sourcing
---
