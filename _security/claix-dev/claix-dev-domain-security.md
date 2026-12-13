---
api_specs:
- filename: claix-dev-documento-a-json-api-openapi.yml
  format: yaml
  label: Claix Documento a JSON API
  slug: claix-dev-documento-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-documento-a-json-api-openapi.yml
- filename: claix-dev-espacios-de-conocimiento-api-openapi.yml
  format: yaml
  label: Claix Espacios de Conocimiento API
  slug: claix-dev-espacios-de-conocimiento-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-espacios-de-conocimiento-api-openapi.yml
- filename: claix-dev-excel-a-json-api-openapi.yml
  format: yaml
  label: Claix Excel a JSON API
  slug: claix-dev-excel-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-excel-a-json-api-openapi.yml
- filename: claix-dev-imagen-a-json-api-openapi.yml
  format: yaml
  label: Claix Imagen a JSON API
  slug: claix-dev-imagen-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-imagen-a-json-api-openapi.yml
- filename: claix-dev-json-a-excel-api-openapi.yml
  format: yaml
  label: Claix JSON a Excel API
  slug: claix-dev-json-a-excel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-json-a-excel-api-openapi.yml
- filename: claix-dev-modo-agente-api-openapi.yml
  format: yaml
  label: Claix Modo Agente API
  slug: claix-dev-modo-agente-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-modo-agente-api-openapi.yml
- filename: claix-dev-pdf-a-json-api-openapi.yml
  format: yaml
  label: Claix PDF a JSON API
  slug: claix-dev-pdf-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-pdf-a-json-api-openapi.yml
- filename: claix-dev-schemas-api-openapi.yml
  format: yaml
  label: Claix Schemas API
  slug: claix-dev-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-schemas-api-openapi.yml
- filename: claix-dev-texto-a-json-api-openapi.yml
  format: yaml
  label: Claix Texto a JSON API
  slug: claix-dev-texto-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-texto-a-json-api-openapi.yml
- filename: claix-dev-ventana-de-contexto-api-openapi.yml
  format: yaml
  label: Claix Ventana de Contexto API
  slug: claix-dev-ventana-de-contexto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-ventana-de-contexto-api-openapi.yml
- filename: claix-dev-audio-a-json-api-openapi.yml
  format: yaml
  label: Claix Audio a JSON API
  slug: claix-dev-audio-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-audio-a-json-api-openapi.yml
- filename: claix-dev-markdown-api-openapi.yml
  format: yaml
  label: Claix Markdown API
  slug: claix-dev-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-markdown-api-openapi.yml
- filename: claix-dev-agents-api-openapi.yml
  format: yaml
  label: Claix Agents API
  slug: claix-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-agents-api-openapi.yml
- filename: claix-dev-guards-api-openapi.yml
  format: yaml
  label: Claix Guards API
  slug: claix-dev-guards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-guards-api-openapi.yml
- filename: claix-dev-retrieve-api-openapi.yml
  format: yaml
  label: Claix Retrieve API
  slug: claix-dev-retrieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-retrieve-api-openapi.yml
- filename: claix-dev-routes-api-openapi.yml
  format: yaml
  label: Claix Routes API
  slug: claix-dev-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-routes-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: claix.dev
  spf: false
hosts:
- cert_expires: Jan  2 20:39:33 2027 GMT
  host: www.claix.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  3 23:11:44 2027 GMT
  host: claix.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Claix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Claix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Claix
provider_slug: claix-dev
slug: claix-dev-domain-security
source_filename: claix-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.claix.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 20:39:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: claix.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 23:11:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: claix.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/claix-dev/security/claix-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Document Processing
- Data Extraction
- Document Intelligence
- PDF
- Excel
- OCR
- Structured Data
- AI Agents
- MCP
- A2A
- Spain
- Company
---
