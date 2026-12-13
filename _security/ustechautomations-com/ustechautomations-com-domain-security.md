---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: ustechautomations.com
  spf: true
hosts:
- cert_expires: Jan 18 21:13:24 2027 GMT
  host: ustechautomations.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: US Tech Automations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US Tech Automations, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: US Tech Automations
provider_slug: ustechautomations-com
slug: ustechautomations-com-domain-security
source_filename: ustechautomations-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ustechautomations.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:13:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ustechautomations.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ustechautomations-com/security/ustechautomations-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automation
- Artificial Intelligence
- Workflows
- Software-as-a-Service
---
