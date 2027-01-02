---
api_specs:
- filename: jam-discovery-api-openapi.yml
  format: yaml
  label: Jam Discovery API
  slug: jam-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-discovery-api-openapi.yml
- filename: jam-health-api-openapi.yml
  format: yaml
  label: Jam Health API
  slug: jam-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-health-api-openapi.yml
- filename: jam-identity-api-openapi.yml
  format: yaml
  label: Jam Identity API
  slug: jam-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-identity-api-openapi.yml
- filename: jam-oauth-api-openapi.yml
  format: yaml
  label: Jam OAuth API
  slug: jam-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-oauth-api-openapi.yml
- filename: jam-openapi-json-api-openapi.yml
  format: yaml
  label: Jam Openapi.json API
  slug: jam-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-openapi-json-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: jam.dev
  spf: true
hosts:
- cert_expires: Feb 21 10:01:42 2027 GMT
  host: jam.dev
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  1 07:22:30 2027 GMT
  host: mcp.jam.dev
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  1 07:22:30 2027 GMT
  host: api.jam.dev
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jam, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Jam
provider_slug: jam
slug: jam-domain-security
source_filename: jam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jam.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:01:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: mcp.jam.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:22:30 2027 GMT\n  hsts: null\n- host: api.jam.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:22:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: jam.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jam/security/jam-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Developer Tools
- Bug Reporting
- Debugging
- Quality Assurance
- Observability
- Screen Recording
- MCP
---
