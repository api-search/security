---
api_specs:
- filename: trytaskin-ai-discovery-api-openapi.yml
  format: yaml
  label: Taskin Discovery API
  slug: trytaskin-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytaskin-ai/openapi/trytaskin-ai-discovery-api-openapi.yml
- filename: trytaskin-ai-tasks-api-openapi.yml
  format: yaml
  label: Taskin Tasks API
  slug: trytaskin-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytaskin-ai/openapi/trytaskin-ai-tasks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: trytaskin.ai
  spf: true
hosts:
- cert_expires: Jan 19 09:55:43 2027 GMT
  host: trytaskin.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Taskin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taskin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Taskin
provider_slug: trytaskin-ai
slug: trytaskin-ai-domain-security
source_filename: trytaskin-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trytaskin.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 09:55:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trytaskin.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trytaskin-ai/security/trytaskin-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Marketplace
- Artificial Intelligence
- Human-in-the-loop
- Automation
- Task Management
---
