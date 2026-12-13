---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: penholder.ai
  spf: false
hosts:
- cert_expires: Dec 25 08:31:14 2026 GMT
  host: penholder.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Penholder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Penholder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Penholder
provider_slug: penholder-ai
slug: penholder-ai-domain-security
source_filename: penholder-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: penholder.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 08:31:14 2026 GMT\n  hsts: false\ndomains:\n- domain: penholder.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/penholder-ai/security/penholder-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Governance
- Agents
- Security
- Database
---
