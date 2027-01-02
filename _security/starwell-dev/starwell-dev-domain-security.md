---
api_specs:
- filename: starwell-dev-answer-api-openapi.yml
  format: yaml
  label: Starwell Answer API
  slug: starwell-dev-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-answer-api-openapi.yml
- filename: starwell-dev-catalog-api-openapi.yml
  format: yaml
  label: Starwell Catalog API
  slug: starwell-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-catalog-api-openapi.yml
- filename: starwell-dev-mcp-api-openapi.yml
  format: yaml
  label: Starwell MCP API
  slug: starwell-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-mcp-api-openapi.yml
- filename: starwell-dev-monitors-api-openapi.yml
  format: yaml
  label: Starwell Monitors API
  slug: starwell-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-monitors-api-openapi.yml
- filename: starwell-dev-sources-api-openapi.yml
  format: yaml
  label: Starwell Sources API
  slug: starwell-dev-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-sources-api-openapi.yml
- filename: starwell-dev-starwell-api-api-openapi.yml
  format: yaml
  label: Starwell Starwell API
  slug: starwell-dev-starwell-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-starwell-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - wre1gtks.up.railway.app.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: starwell.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 21:31:34 2027 GMT
  host: starwell.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Starwell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Starwell, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Starwell
provider_slug: starwell-dev
slug: starwell-dev-domain-security
source_filename: starwell-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: starwell.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 21:31:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: starwell.dev\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - wre1gtks.up.railway.app.\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/starwell-dev/security/starwell-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data
- Artificial Intelligence
- Statistics
- Open Data
---
