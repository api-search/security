---
api_specs:
- filename: taskdeck-me-openapi-generated.yml
  format: yaml
  label: TaskDeck API
  slug: taskdeck-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskdeck-me/openapi/_ae-authored/taskdeck-me-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: taskdeck.me
  spf: true
hosts:
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: taskdeck.me
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TaskDeck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TaskDeck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TaskDeck
provider_slug: taskdeck-me
slug: taskdeck-me-domain-security
source_filename: taskdeck-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taskdeck.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: taskdeck.me\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskdeck-me/security/taskdeck-me-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Task Management
- Collaboration
- Automation
- Small Teams
---
