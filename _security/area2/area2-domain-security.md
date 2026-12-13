---
api_specs:
- filename: area2-openapi-generated.yml
  format: yaml
  label: Area2 Perception Gateway API
  slug: area2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area2/openapi/_ae-authored/area2-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: area2.ai
  spf: true
hosts:
- cert_expires: Mar  4 07:52:38 2027 GMT
  host: area2.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Area2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Area2, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Area2
provider_slug: area2
slug: area2-domain-security
source_filename: area2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: area2.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 07:52:38 2027 GMT\n  hsts: false\ndomains:\n- domain: area2.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/area2/security/area2-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Presence
- Artificial Intelligence
- Interaction
- Privacy
- Developers
- Assistant
- Human-Computer Interaction
- Agents
- Typing Dynamics
- Context
---
