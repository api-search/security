---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: equitus.ai
  spf: true
hosts:
- cert_expires: Jan  3 22:20:04 2027 GMT
  host: equitus.ai
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Equitus.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Equitus.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Equitus.ai
provider_slug: equitusai
slug: equitusai-domain-security
source_filename: equitusai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equitus.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 22:20:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: equitus.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/equitusai/security/equitusai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Data Platform
- Knowledge Graph
- Enterprise
- Privacy
---
