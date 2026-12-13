---
api_specs:
- filename: zaptu-ai-health-api-openapi.yml
  format: yaml
  label: Zaptu Health API
  slug: zaptu-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaptu-ai/openapi/zaptu-ai-health-api-openapi.yml
- filename: zaptu-ai-intake-api-openapi.yml
  format: yaml
  label: Zaptu Intake API
  slug: zaptu-ai-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaptu-ai/openapi/zaptu-ai-intake-api-openapi.yml
- filename: zaptu-ai-services-api-openapi.yml
  format: yaml
  label: Zaptu Services API
  slug: zaptu-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaptu-ai/openapi/zaptu-ai-services-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zaptu.ai
  spf: true
hosts:
- cert_expires: Feb 20 15:48:22 2027 GMT
  host: zaptu.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zaptu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zaptu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zaptu
provider_slug: zaptu-ai
slug: zaptu-ai-domain-security
source_filename: zaptu-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zaptu.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:48:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zaptu.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zaptu-ai/security/zaptu-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Home Services
- Marketplace
- Consumer Platform
- Service Requests
- AI Integration
---
