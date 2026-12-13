---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: revelara.ai
  spf: true
hosts:
- cert_expires: Jan 14 15:22:25 2027 GMT
  host: revelara.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Revelara Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revelara, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Revelara
provider_slug: revelara-ai
slug: revelara-ai-domain-security
source_filename: revelara-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: revelara.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 15:22:25 2027 GMT\n  hsts: false\ndomains:\n- domain: revelara.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revelara-ai/security/revelara-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Reliability
- Developer Tools
- SRE
- Risk Management
- Artificial Intelligence
---
