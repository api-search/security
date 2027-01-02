---
api_specs:
- filename: tender-agents-com-agent-discovery-api-openapi.yml
  format: yaml
  label: tender-agents-com Agent Discovery API
  slug: tender-agents-com-agent-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-agent-discovery-api-openapi.yml
- filename: tender-agents-com-erp-export-api-openapi.yml
  format: yaml
  label: tender-agents-com ERP Export API
  slug: tender-agents-com-erp-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-erp-export-api-openapi.yml
- filename: tender-agents-com-gaeb-api-openapi.yml
  format: yaml
  label: tender-agents-com Gaeb API
  slug: tender-agents-com-gaeb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-gaeb-api-openapi.yml
- filename: tender-agents-com-keys-api-openapi.yml
  format: yaml
  label: tender-agents-com Keys API
  slug: tender-agents-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-keys-api-openapi.yml
- filename: tender-agents-com-mcp-api-openapi.yml
  format: yaml
  label: tender-agents-com MCP API
  slug: tender-agents-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-mcp-api-openapi.yml
- filename: tender-agents-com-oauth-api-openapi.yml
  format: yaml
  label: tender-agents-com OAuth API
  slug: tender-agents-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-oauth-api-openapi.yml
- filename: tender-agents-com-profiles-api-openapi.yml
  format: yaml
  label: tender-agents-com Profiles API
  slug: tender-agents-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-profiles-api-openapi.yml
- filename: tender-agents-com-signup-api-openapi.yml
  format: yaml
  label: tender-agents-com Signup API
  slug: tender-agents-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-signup-api-openapi.yml
- filename: tender-agents-com-source-status-api-openapi.yml
  format: yaml
  label: tender-agents-com Source Status API
  slug: tender-agents-com-source-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-source-status-api-openapi.yml
- filename: tender-agents-com-tenders-api-openapi.yml
  format: yaml
  label: tender-agents-com Tenders API
  slug: tender-agents-com-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-tenders-api-openapi.yml
- filename: tender-agents-com-tenders-public-api-openapi.yml
  format: yaml
  label: tender-agents-com Tenders Public API
  slug: tender-agents-com-tenders-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-tenders-public-api-openapi.yml
- filename: tender-agents-com-webhooks-api-openapi.yml
  format: yaml
  label: tender-agents-com Webhooks API
  slug: tender-agents-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-agents-com/openapi/tender-agents-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tender-agents.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 18:31:32 2027 GMT
  host: tender-agents.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:07:18 2027 GMT
  host: www.tender-agents.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 12:26:29 2027 GMT
  host: app.tender-agents.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: tender-agents-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tender-agents-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: tender-agents-com
provider_slug: tender-agents-com
slug: tender-agents-com-domain-security
source_filename: tender-agents-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tender-agents.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 18:31:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.tender-agents.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:07:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.tender-agents.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:26:29 2027 GMT\n  hsts: null\ndomains:\n- domain: tender-agents.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tender-agents-com/security/tender-agents-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- EU
- Procurement
- Tenders
- Artificial Intelligence
- Public Data
---
