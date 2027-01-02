---
api_specs:
- filename: formal-api-openapi-generated.yml
  format: yaml
  label: Formal api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formal/openapi/_ae-authored/formal-api-openapi-generated.yml
- filename: formal-api-reference-openapi-generated.yml
  format: yaml
  label: Formal api reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formal/openapi/_ae-authored/formal-api-reference-openapi-generated.yml
- filename: formal-guides-openapi-generated.yml
  format: yaml
  label: Formal guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formal/openapi/_ae-authored/formal-guides-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: formal.ai
  spf: true
hosts:
- cert_expires: Jan 16 01:56:48 2027 GMT
  host: formal.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Formal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Formal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Formal
provider_slug: formal
slug: formal-domain-security
source_filename: formal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: formal.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 01:56:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: formal.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formal/security/formal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Network Security
- Privileged Access Management
- AI Agent Security
- Secure Web Gateway
- Policy as Code
- Identity and Access Management
---
