---
api_specs:
- filename: pethost-dev-openapi-generated.yml
  format: yaml
  label: Pethost API
  slug: pethost-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pethost-dev/openapi/_ae-authored/pethost-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-20'
    index:
    - alpn:
      - mcp
      target: mcp.pethost.dev
    published: true
  dnssec: true
  domain: pethost.dev
  spf: true
hosts:
- cert_expires: Jan  6 22:57:49 2027 GMT
  host: pethost.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pethost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pethost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pethost
provider_slug: pethost-dev
slug: pethost-dev-domain-security
source_filename: pethost-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pethost.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 22:57:49 2027 GMT\n  hsts: false\ndomains:\n- domain: pethost.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: true\n    index:\n    - target: mcp.pethost.dev\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/pethost-dev/security/pethost-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Cloud
- Hosting
- Docker
- AI Agents
- Low Cost
---
