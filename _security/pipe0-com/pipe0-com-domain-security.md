---
api_specs:
- filename: pipe0-com-openapi-openapi.json
  format: json
  label: Pipe0 API Openapi API
  slug: pipe0-api-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipe0-com/openapi/_original/pipe0-com-openapi-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pipe0.com
  spf: true
hosts:
- cert_expires: Feb 18 06:44:48 2027 GMT
  host: pipe0.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pipe0 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pipe0, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: pipe0
provider_slug: pipe0-com
slug: pipe0-com-domain-security
source_filename: pipe0-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pipe0.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 06:44:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pipe0.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pipe0-com/security/pipe0-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- GTM Automation
- Data Enrichment
- MCP Server
- AI Platform
- Lead Routing
---
