---
api_specs:
- filename: go-foresee-com-confirm-api-openapi.yml
  format: yaml
  label: Foresee Insurance Services, LLC Confirm API
  slug: go-foresee-com-confirm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/go-foresee-com/openapi/go-foresee-com-confirm-api-openapi.yml
- filename: go-foresee-com-estimate-api-openapi.yml
  format: yaml
  label: Foresee Insurance Services, LLC Estimate API
  slug: go-foresee-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/go-foresee-com/openapi/go-foresee-com-estimate-api-openapi.yml
- filename: go-foresee-com-mcp-api-openapi.yml
  format: yaml
  label: Foresee Insurance Services, LLC MCP API
  slug: go-foresee-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/go-foresee-com/openapi/go-foresee-com-mcp-api-openapi.yml
- filename: go-foresee-com-ops-api-openapi.yml
  format: yaml
  label: Foresee Insurance Services, LLC Ops API
  slug: go-foresee-com-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/go-foresee-com/openapi/go-foresee-com-ops-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: go-foresee.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Feb  5 05:02:29 2027 GMT
  host: go-foresee.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 11:18:24 2027 GMT
  host: mcp.go-foresee.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 17:55:19 2027 GMT
  host: agents.go-foresee.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Foresee Insurance Services, LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Foresee Insurance Services, LLC, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Foresee Insurance Services, LLC
provider_slug: go-foresee-com
slug: go-foresee-com-domain-security
source_filename: go-foresee-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: go-foresee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 05:02:29 2027 GMT\n  hsts: false\n- host: mcp.go-foresee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 11:18:24 2027 GMT\n  hsts: null\n- host: agents.go-foresee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:55:19 2027 GMT\n  hsts: null\ndomains:\n- domain: go-foresee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/go-foresee-com/security/go-foresee-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Insurance
- Artificial Intelligence
- Personal Finance
- Quote Engine
- Company
---
