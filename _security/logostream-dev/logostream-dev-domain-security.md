---
api_specs:
- filename: logostream-dev-3d-airport-map-beta-api-openapi.yml
  format: yaml
  label: Logostream 3D Airport Map (Beta) API
  slug: logostream-dev-3d-airport-map-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-3d-airport-map-beta-api-openapi.yml
- filename: logostream-dev-airlines-api-openapi.yml
  format: yaml
  label: Logostream Airlines API
  slug: logostream-dev-airlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-airlines-api-openapi.yml
- filename: logostream-dev-airport-diagrams-api-openapi.yml
  format: yaml
  label: Logostream Airport Diagrams API
  slug: logostream-dev-airport-diagrams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-airport-diagrams-api-openapi.yml
- filename: logostream-dev-aviation-data-api-api-openapi.yml
  format: yaml
  label: Logostream Aviation Data API
  slug: logostream-dev-aviation-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-aviation-data-api-api-openapi.yml
- filename: logostream-dev-livery-api-api-openapi.yml
  format: yaml
  label: Logostream Livery API
  slug: logostream-dev-livery-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-livery-api-api-openapi.yml
- filename: logostream-dev-logo-api-api-openapi.yml
  format: yaml
  label: Logostream Logo API
  slug: logostream-dev-logo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-logo-api-api-openapi.yml
- filename: logostream-dev-map-api-api-openapi.yml
  format: yaml
  label: Logostream Map API
  slug: logostream-dev-map-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-map-api-api-openapi.yml
- filename: logostream-dev-mcp-server-api-openapi.yml
  format: yaml
  label: Logostream MCP Server API
  slug: logostream-dev-mcp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-mcp-server-api-openapi.yml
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
  domain: logostream.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 23:02:19 2027 GMT
  host: logostream.dev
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
- cert_expires: Feb 27 20:27:38 2027 GMT
  host: docs.logostream.dev
  hsts: false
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
- cert_expires: Feb 27 13:59:20 2027 GMT
  host: aviation-api.logostream.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Logostream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Logostream, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Logostream
provider_slug: logostream-dev
slug: logostream-dev-domain-security
source_filename: logostream-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: logostream.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:02:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.logostream.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:27:38 2027 GMT\n  hsts: false\n- host: aviation-api.logostream.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:59:20 2027 GMT\n  hsts: null\ndomains:\n- domain: logostream.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/logostream-dev/security/logostream-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Logo
- Travel
---
