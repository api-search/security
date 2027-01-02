---
api_specs:
- filename: altur-call-api-openapi.yml
  format: yaml
  label: Altur Call API
  slug: altur-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-call-api-openapi.yml
- filename: altur-calls-api-openapi.yml
  format: yaml
  label: Altur Calls API
  slug: altur-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-calls-api-openapi.yml
- filename: altur-campaigns-api-openapi.yml
  format: yaml
  label: Altur Campaigns API
  slug: altur-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-campaigns-api-openapi.yml
- filename: altur-enduser-api-openapi.yml
  format: yaml
  label: Altur Enduser API
  slug: altur-enduser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-enduser-api-openapi.yml
- filename: altur-message-api-openapi.yml
  format: yaml
  label: Altur Message API
  slug: altur-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-message-api-openapi.yml
- filename: altur-thread-api-openapi.yml
  format: yaml
  label: Altur Thread API
  slug: altur-thread-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altur/openapi/altur-thread-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: altur.io
  spf: true
hosts:
- cert_expires: Feb 13 05:34:29 2027 GMT
  host: altur.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Altur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Altur, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Altur
provider_slug: altur
slug: altur-domain-security
source_filename: altur-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: altur.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:34:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: altur.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/altur/security/altur-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Voice AI
- AI Agents
- Debt Collection
- Payments
- Sales
- Conversational AI
- WhatsApp
---
