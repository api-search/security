---
api_specs:
- filename: presify-io-discovery-api-openapi.yml
  format: yaml
  label: Presify Discovery API
  slug: presify-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-discovery-api-openapi.yml
- filename: presify-io-documents-api-openapi.yml
  format: yaml
  label: Presify Documents API
  slug: presify-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-documents-api-openapi.yml
- filename: presify-io-health-api-openapi.yml
  format: yaml
  label: Presify Health API
  slug: presify-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-health-api-openapi.yml
- filename: presify-io-mcp-api-openapi.yml
  format: yaml
  label: Presify MCP API
  slug: presify-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-mcp-api-openapi.yml
- filename: presify-io-oauth-api-openapi.yml
  format: yaml
  label: Presify OAuth API
  slug: presify-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-oauth-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: presify.io
  spf: true
hosts:
- cert_expires: Jan  7 23:59:59 2027 GMT
  host: presify.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Presify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Presify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Presify
provider_slug: presify-io
slug: presify-io-domain-security
source_filename: presify-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: presify.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: presify.io\n  dnssec: true\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/presify-io/security/presify-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Team
- Presence
- Monitoring
- Artificial Intelligence
---
