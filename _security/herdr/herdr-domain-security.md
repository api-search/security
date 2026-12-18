---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: herdr.dev
  spf: true
hosts:
- cert_expires: Jan 28 18:03:47 2027 GMT
  host: herdr.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Herdr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Herdr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Herdr
provider_slug: herdr
slug: herdr-domain-security
source_filename: herdr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: herdr.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:03:47 2027 GMT\n  hsts: false\ndomains:\n- domain: herdr.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/herdr/security/herdr-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- AI Coding Agents
- Developer Tools
- Terminal
- Workspace Manager
- CLI
- Agent Orchestration
- Y Combinator
---
