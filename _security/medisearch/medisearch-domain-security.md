---
api_specs:
- filename: medisearch-fastapi-api-openapi.yml
  format: yaml
  label: MediSearch Fast API
  slug: medisearch-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medisearch/openapi/medisearch-fastapi-api-openapi.yml
- filename: medisearch-healthz-api-openapi.yml
  format: yaml
  label: MediSearch Healthz API
  slug: medisearch-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medisearch/openapi/medisearch-healthz-api-openapi.yml
- filename: medisearch-medisearch-api-api-openapi.yml
  format: yaml
  label: MediSearch MediSearch API
  slug: medisearch-medisearch-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medisearch/openapi/medisearch-medisearch-api-api-openapi.yml
- filename: medisearch-sse-api-openapi.yml
  format: yaml
  label: MediSearch Sse API
  slug: medisearch-sse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medisearch/openapi/medisearch-sse-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: medisearch.io
  spf: true
hosts:
- cert_expires: Jan 26 23:37:27 2027 GMT
  host: medisearch.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MediSearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MediSearch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: MediSearch
provider_slug: medisearch
slug: medisearch-domain-security
source_filename: medisearch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: medisearch.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:37:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: medisearch.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medisearch/security/medisearch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Medical
- Artificial Intelligence
- Search
- Server-Sent Events
- Clinical Decision Support
---
