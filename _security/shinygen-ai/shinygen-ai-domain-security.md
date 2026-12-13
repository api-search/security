---
api_specs:
- filename: shinygen-ai-openapi-generated.yml
  format: yaml
  label: Shiny Gen API
  slug: shinygen-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinygen-ai/openapi/_ae-authored/shinygen-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shinygen.ai
  spf: true
hosts:
- cert_expires: Jan 26 19:18:38 2027 GMT
  host: shinygen.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shiny Gen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shiny Gen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shiny Gen
provider_slug: shinygen-ai
slug: shinygen-ai-domain-security
source_filename: shinygen-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shinygen.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 19:18:38 2027 GMT\n  hsts: false\ndomains:\n- domain: shinygen.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shinygen-ai/security/shinygen-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI game maker
- retro games
- homebrew ROM
---
