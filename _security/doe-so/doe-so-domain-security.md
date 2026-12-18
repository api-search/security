---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: doe.so
  spf: true
hosts:
- cert_expires: Jun  7 06:27:11 2027 GMT
  host: doe.so
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Doe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Doe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Doe
provider_slug: doe-so
slug: doe-so-domain-security
source_filename: doe-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: doe.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 06:27:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: doe.so\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doe-so/security/doe-so-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Enterprise
- Productivity
- Knowledge Management
- Integrations
- Y Combinator
---
