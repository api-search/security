---
api_specs:
- filename: openscaffold-openapi-generated.yml
  format: yaml
  label: OpenScaffold Custom Source API
  slug: openscaffold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscaffold/openapi/_ae-authored/openscaffold-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: openscaffold.ai
  spf: false
hosts:
- cert_expires: Jan 24 23:52:12 2027 GMT
  host: openscaffold.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenScaffold Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenScaffold, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: OpenScaffold
provider_slug: openscaffold
slug: openscaffold-domain-security
source_filename: openscaffold-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openscaffold.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 23:52:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: openscaffold.ai\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openscaffold/security/openscaffold-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Deployment
- AI Agents
- Customer Intelligence
- MCP
- Developer Tools
- Playbooks
- Integration
---
