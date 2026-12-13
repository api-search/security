---
api_specs:
- filename: vibekit-bot-openapi-generated.yml
  format: yaml
  label: VibeKit API
  slug: vibekit-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibekit-bot/openapi/_ae-authored/vibekit-bot-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-28'
    index:
    - alpn:
      - h2
      target: vibekit.bot
    published: true
  dnssec: true
  domain: vibekit.bot
  spf: true
hosts:
- cert_expires: Feb  9 18:46:56 2027 GMT
  host: vibekit.bot
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VibeKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VibeKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: VibeKit
provider_slug: vibekit-bot
slug: vibekit-bot-domain-security
source_filename: vibekit-bot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vibekit.bot\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:46:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vibekit.bot\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: true\n    index:\n    - target: vibekit.bot\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/vibekit-bot/security/vibekit-bot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Development
- Bots
- Platform
---
