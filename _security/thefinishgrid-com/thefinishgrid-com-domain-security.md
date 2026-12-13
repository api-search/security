---
api_specs:
- filename: thefinishgrid-com-discovery-api-openapi.yml
  format: yaml
  label: Finish Grid Discovery API
  slug: thefinishgrid-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefinishgrid-com/openapi/thefinishgrid-com-discovery-api-openapi.yml
- filename: thefinishgrid-com-mcp-api-openapi.yml
  format: yaml
  label: Finish Grid MCP API
  slug: thefinishgrid-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefinishgrid-com/openapi/thefinishgrid-com-mcp-api-openapi.yml
- filename: thefinishgrid-com-tasks-api-openapi.yml
  format: yaml
  label: Finish Grid Tasks API
  slug: thefinishgrid-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefinishgrid-com/openapi/thefinishgrid-com-tasks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: thefinishgrid.com
  spf: true
hosts:
- cert_expires: Feb  1 03:58:21 2027 GMT
  host: thefinishgrid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Finish Grid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finish Grid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Finish Grid
provider_slug: thefinishgrid-com
slug: thefinishgrid-com-domain-security
source_filename: thefinishgrid-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thefinishgrid.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:58:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thefinishgrid.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thefinishgrid-com/security/thefinishgrid-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Productivity
- Task Management
- Software-as-a-Service
- Personal Development
- Company
---
