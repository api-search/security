---
api_specs:
- filename: docrocket-ai-brand-from-url-api-openapi.yml
  format: yaml
  label: docrocket-ai Brand From Url API
  slug: docrocket-ai-brand-from-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docrocket-ai/openapi/docrocket-ai-brand-from-url-api-openapi.yml
- filename: docrocket-ai-generate-document-api-openapi.yml
  format: yaml
  label: docrocket-ai Generate Document API
  slug: docrocket-ai-generate-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docrocket-ai/openapi/docrocket-ai-generate-document-api-openapi.yml
- filename: docrocket-ai-get-document-api-openapi.yml
  format: yaml
  label: docrocket-ai Get Document API
  slug: docrocket-ai-get-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docrocket-ai/openapi/docrocket-ai-get-document-api-openapi.yml
- filename: docrocket-ai-https-json-api-api-openapi.yml
  format: yaml
  label: docrocket-ai HTTPS JSON API
  slug: docrocket-ai-https-json-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docrocket-ai/openapi/docrocket-ai-https-json-api-api-openapi.yml
- filename: docrocket-ai-list-brands-api-openapi.yml
  format: yaml
  label: docrocket-ai List Brands API
  slug: docrocket-ai-list-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docrocket-ai/openapi/docrocket-ai-list-brands-api-openapi.yml
- filename: docrocket-ai-list-components-api-openapi.yml
  format: yaml
  label: docrocket-ai List Components API
  slug: docrocket-ai-list-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docrocket-ai/openapi/docrocket-ai-list-components-api-openapi.yml
- filename: docrocket-ai-list-templates-api-openapi.yml
  format: yaml
  label: docrocket-ai List Templates API
  slug: docrocket-ai-list-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docrocket-ai/openapi/docrocket-ai-list-templates-api-openapi.yml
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
  domain: docrocket.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  6 23:59:59 2027 GMT
  host: docrocket.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  6 23:59:59 2027 GMT
  host: api.docrocket.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: mcp.docrocket.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: docrocket-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for docrocket-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: docrocket-ai
provider_slug: docrocket-ai
slug: docrocket-ai-domain-security
source_filename: docrocket-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docrocket.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: false\n- host: api.docrocket.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\n- host: mcp.docrocket.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: docrocket.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docrocket-ai/security/docrocket-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Document Generation
- Multi-tenant SaaS
- Brand Extraction
- PDF Generation
- AI Agents
- MCP Protocol
- SaaS Integration
---
