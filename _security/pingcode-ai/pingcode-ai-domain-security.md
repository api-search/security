---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: pingcode.ai
  spf: true
hosts:
- cert_expires: Jan 18 13:27:49 2027 GMT
  host: pingcode.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PingCode AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PingCode AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PingCode AI
provider_slug: pingcode-ai
slug: pingcode-ai-domain-security
source_filename: pingcode-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pingcode.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 13:27:49 2027 GMT\n  hsts: false\ndomains:\n- domain: pingcode.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pingcode-ai/security/pingcode-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Developer Tools
- Software-as-a-Service
---
