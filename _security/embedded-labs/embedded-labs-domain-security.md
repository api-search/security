---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: embeddedlabs.ai
  spf: true
hosts:
- cert_expires: Feb  3 04:36:22 2027 GMT
  host: embeddedlabs.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Embedded Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Embedded Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Embedded Labs
provider_slug: embedded-labs
slug: embedded-labs-domain-security
source_filename: embedded-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: embeddedlabs.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 04:36:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: embeddedlabs.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/embedded-labs/security/embedded-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Enterprise AI
- AI Agents
- Healthcare
- Life Sciences
- Revenue Cycle Management
- Consulting
---
