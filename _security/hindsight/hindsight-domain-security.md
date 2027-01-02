---
api_specs:
- filename: hindsight-chat-api-openapi.yml
  format: yaml
  label: Hindsight Chat API
  slug: hindsight-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-chat-api-openapi.yml
- filename: hindsight-deals-api-openapi.yml
  format: yaml
  label: Hindsight Deals API
  slug: hindsight-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-deals-api-openapi.yml
- filename: hindsight-documents-api-openapi.yml
  format: yaml
  label: Hindsight Documents API
  slug: hindsight-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-documents-api-openapi.yml
- filename: hindsight-interviews-api-openapi.yml
  format: yaml
  label: Hindsight Interviews API
  slug: hindsight-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-interviews-api-openapi.yml
- filename: hindsight-tools-api-openapi.yml
  format: yaml
  label: Hindsight Tools API
  slug: hindsight-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-tools-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: usehindsight.com
  spf: true
hosts:
- cert_expires: Feb 26 02:22:24 2027 GMT
  host: www.usehindsight.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hindsight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hindsight, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hindsight
provider_slug: hindsight
slug: hindsight-domain-security
source_filename: hindsight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usehindsight.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:22:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usehindsight.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hindsight/security/hindsight-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sales
- Revenue Intelligence
- Win-Loss Analysis
- Competitive Intelligence
- AI Agents
- MCP
- Go-To-Market
---
