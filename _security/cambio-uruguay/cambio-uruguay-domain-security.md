---
api_specs:
- filename: cambio-uruguay-aduana-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Aduana API
  slug: cambio-uruguay-aduana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-aduana-api-openapi.yml
- filename: cambio-uruguay-ai-insights-api-openapi.yml
  format: yaml
  label: Cambio Uruguay AI Insights API
  slug: cambio-uruguay-ai-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-ai-insights-api-openapi.yml
- filename: cambio-uruguay-banks-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Banks API
  slug: cambio-uruguay-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-banks-api-openapi.yml
- filename: cambio-uruguay-bcu-api-openapi.yml
  format: yaml
  label: Cambio Uruguay BCU API
  slug: cambio-uruguay-bcu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-bcu-api-openapi.yml
- filename: cambio-uruguay-debug-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Debug API
  slug: cambio-uruguay-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-debug-api-openapi.yml
- filename: cambio-uruguay-evolution-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Evolution API
  slug: cambio-uruguay-evolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-evolution-api-openapi.yml
- filename: cambio-uruguay-exchange-data-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Exchange Data API
  slug: cambio-uruguay-exchange-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-exchange-data-api-openapi.yml
- filename: cambio-uruguay-geocoding-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Geocoding API
  slug: cambio-uruguay-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-geocoding-api-openapi.yml
- filename: cambio-uruguay-health-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Health API
  slug: cambio-uruguay-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-health-api-openapi.yml
- filename: cambio-uruguay-indicators-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Indicators API
  slug: cambio-uruguay-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-indicators-api-openapi.yml
- filename: cambio-uruguay-locations-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Locations API
  slug: cambio-uruguay-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-locations-api-openapi.yml
- filename: cambio-uruguay-parameters-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Parameters API
  slug: cambio-uruguay-parameters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-parameters-api-openapi.yml
- filename: cambio-uruguay-regional-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Regional API
  slug: cambio-uruguay-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-regional-api-openapi.yml
- filename: cambio-uruguay-precios-api-openapi.yml
  format: yaml
  label: Cambio Uruguay Precios API
  slug: cambio-uruguay-precios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-uruguay/openapi/cambio-uruguay-precios-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cambio-uruguay.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 22:39:51 2027 GMT
  host: cambio-uruguay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 22:39:51 2027 GMT
  host: mcp.cambio-uruguay.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 22:39:51 2027 GMT
  host: api.cambio-uruguay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cambio Uruguay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cambio Uruguay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cambio Uruguay
provider_slug: cambio-uruguay
slug: cambio-uruguay-domain-security
source_filename: cambio-uruguay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cambio-uruguay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 22:39:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.cambio-uruguay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 22:39:51 2027 GMT\n  hsts: null\n- host: api.cambio-uruguay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 22:39:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cambio-uruguay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cambio-uruguay/security/cambio-uruguay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Currency
- Exchange Rates
- Finance
- Uruguay
- Latin America
- MCP
- Agent-Native
- Open Source
---
