---
api_specs:
- filename: ashr-openapi-generated.yml
  format: yaml
  label: Ashr API
  slug: ashr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ashr/openapi/_ae-authored/ashr-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: ashr.io
  spf: true
hosts:
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: ashr.io
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 16 23:59:59 2027 GMT
  host: api.ashr.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ashr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ashr, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ashr
provider_slug: ashr
slug: ashr-domain-security
source_filename: ashr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ashr.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: false\n- host: api.ashr.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ashr.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ashr/security/ashr-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Agents
- Agent Testing
- Evaluation
- Observability
- LLM
- Developer Tools
- SDK
---
