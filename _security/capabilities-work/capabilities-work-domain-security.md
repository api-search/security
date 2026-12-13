---
api_specs:
- filename: capabilities-work-setup-api-openapi.yml
  format: yaml
  label: capabilities.work Setup API
  slug: capabilities-work-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capabilities-work/openapi/capabilities-work-setup-api-openapi.yml
- filename: capabilities-work-solutions-api-openapi.yml
  format: yaml
  label: capabilities.work Solutions API
  slug: capabilities-work-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capabilities-work/openapi/capabilities-work-solutions-api-openapi.yml
- filename: capabilities-work-meta-api-openapi.yml
  format: yaml
  label: capabilities.work Meta API
  slug: capabilities-work-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capabilities-work/openapi/capabilities-work-meta-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: capabilities.work
  spf: true
hosts:
- cert_expires: Feb 11 23:16:53 2027 GMT
  host: capabilities.work
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: capabilities.work Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for capabilities.work, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: capabilities.work
provider_slug: capabilities-work
slug: capabilities-work-domain-security
source_filename: capabilities-work-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: capabilities.work\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:16:53 2027 GMT\n  hsts: false\ndomains:\n- domain: capabilities.work\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capabilities-work/security/capabilities-work-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- API Discovery
- Search
- MCP
- A2A
- Agents
- API Catalog
---
