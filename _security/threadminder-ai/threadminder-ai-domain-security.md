---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: threadminder.ai
  spf: true
hosts:
- cert_expires: Jan  4 22:16:16 2027 GMT
  host: threadminder.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Threadminder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Threadminder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Threadminder
provider_slug: threadminder-ai
slug: threadminder-ai-domain-security
source_filename: threadminder-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: threadminder.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 22:16:16 2027 GMT\n  hsts: false\ndomains:\n- domain: threadminder.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/threadminder-ai/security/threadminder-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Project Management
- Privacy
- Software-as-a-Service
- Productivity
---
