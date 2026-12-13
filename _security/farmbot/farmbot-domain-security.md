---
api_specs:
- filename: farmbot-openapi-generated.yml
  format: yaml
  label: Farmbot API
  slug: farmbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmbot/openapi/_ae-authored/farmbot-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: farm.bot
  spf: true
hosts:
- cert_expires: Feb 22 16:40:30 2027 GMT
  host: farm.bot
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Farmbot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farmbot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Farmbot
provider_slug: farmbot
slug: farmbot-domain-security
source_filename: farmbot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: farm.bot\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 16:40:30 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: farm.bot\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farmbot/security/farmbot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agriculture
- Open Source
- Robotics
- Automation
- Community
---
