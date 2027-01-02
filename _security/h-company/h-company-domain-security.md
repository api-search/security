---
api_specs:
- filename: h-company-agents-api-openapi.yml
  format: yaml
  label: H Company Agents API
  slug: h-company-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h-company/openapi/h-company-agents-api-openapi.yml
- filename: h-company-browser-profiles-api-openapi.yml
  format: yaml
  label: H Company Browser Profiles API
  slug: h-company-browser-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h-company/openapi/h-company-browser-profiles-api-openapi.yml
- filename: h-company-environments-api-openapi.yml
  format: yaml
  label: H Company Environments API
  slug: h-company-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h-company/openapi/h-company-environments-api-openapi.yml
- filename: h-company-quota-api-openapi.yml
  format: yaml
  label: H Company Quota API
  slug: h-company-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h-company/openapi/h-company-quota-api-openapi.yml
- filename: h-company-schedules-api-openapi.yml
  format: yaml
  label: H Company Schedules API
  slug: h-company-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h-company/openapi/h-company-schedules-api-openapi.yml
- filename: h-company-sessions-api-openapi.yml
  format: yaml
  label: H Company Sessions API
  slug: h-company-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h-company/openapi/h-company-sessions-api-openapi.yml
- filename: h-company-skills-api-openapi.yml
  format: yaml
  label: H Company Skills API
  slug: h-company-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h-company/openapi/h-company-skills-api-openapi.yml
- filename: h-company-vaults-api-openapi.yml
  format: yaml
  label: H Company Vaults API
  slug: h-company-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h-company/openapi/h-company-vaults-api-openapi.yml
- filename: h-company-webhooks-api-openapi.yml
  format: yaml
  label: H Company Webhooks API
  slug: h-company-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h-company/openapi/h-company-webhooks-api-openapi.yml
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
  domain: hcompany.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 12:17:10 2027 GMT
  host: www.hcompany.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 03:41:35 2027 GMT
  host: hub.hcompany.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 15 01:03:15 2027 GMT
  host: api.hcompany.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: H Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for H Company, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: H Company
provider_slug: h-company
slug: h-company-domain-security
source_filename: h-company-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hcompany.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:17:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: hub.hcompany.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 03:41:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hcompany.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 01:03:15 2027 GMT\n  hsts: null\ndomains:\n- domain: hcompany.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/h-company/security/h-company-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Computer Use
- Automation
- Machine Learning
- Browser Automation
- LLM
- MCP
- Developer Tools
- Foundation Models
---
