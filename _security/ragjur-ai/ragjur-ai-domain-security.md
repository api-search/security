---
api_specs:
- filename: ragjur-ai-alertas-api-openapi.yml
  format: yaml
  label: RAGJur Alertas API
  slug: ragjur-ai-alertas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-alertas-api-openapi.yml
- filename: ragjur-ai-busca-api-openapi.yml
  format: yaml
  label: RAGJur Busca API
  slug: ragjur-ai-busca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-busca-api-openapi.yml
- filename: ragjur-ai-classifica-o-api-openapi.yml
  format: yaml
  label: RAGJur Classificação API
  slug: ragjur-ai-classifica-o-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-classifica-o-api-openapi.yml
- filename: ragjur-ai-djen-api-openapi.yml
  format: yaml
  label: RAGJur DJEN API
  slug: ragjur-ai-djen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-djen-api-openapi.yml
- filename: ragjur-ai-ia-api-openapi.yml
  format: yaml
  label: RAGJur IA API
  slug: ragjur-ai-ia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-ia-api-openapi.yml
- filename: ragjur-ai-jurimetria-api-openapi.yml
  format: yaml
  label: RAGJur Jurimetria API
  slug: ragjur-ai-jurimetria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-jurimetria-api-openapi.yml
- filename: ragjur-ai-sistema-api-openapi.yml
  format: yaml
  label: RAGJur Sistema API
  slug: ragjur-ai-sistema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-sistema-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: ragjur.ai
  spf: true
hosts:
- cert_expires: Jan  2 12:04:58 2027 GMT
  host: ragjur.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RAGJur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RAGJur, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RAGJur
provider_slug: ragjur-ai
slug: ragjur-ai-domain-security
source_filename: ragjur-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ragjur.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 12:04:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ragjur.ai\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ragjur-ai/security/ragjur-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Legal Tech
- Artificial Intelligence
- Search
- Brazil
- Jurimetria
---
