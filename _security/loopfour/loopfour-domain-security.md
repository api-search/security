---
api_specs:
- filename: loopfour-agents-api-openapi.yml
  format: yaml
  label: Loopfour Agents API
  slug: loopfour-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-agents-api-openapi.yml
- filename: loopfour-blocks-api-openapi.yml
  format: yaml
  label: Loopfour Blocks API
  slug: loopfour-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-blocks-api-openapi.yml
- filename: loopfour-connections-api-openapi.yml
  format: yaml
  label: Loopfour Connections API
  slug: loopfour-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-connections-api-openapi.yml
- filename: loopfour-runs-api-openapi.yml
  format: yaml
  label: Loopfour Runs API
  slug: loopfour-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-runs-api-openapi.yml
- filename: loopfour-secrets-api-openapi.yml
  format: yaml
  label: Loopfour Secrets API
  slug: loopfour-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-secrets-api-openapi.yml
- filename: loopfour-tables-api-openapi.yml
  format: yaml
  label: Loopfour Tables API
  slug: loopfour-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-tables-api-openapi.yml
- filename: loopfour-webhooks-api-openapi.yml
  format: yaml
  label: Loopfour Webhooks API
  slug: loopfour-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-webhooks-api-openapi.yml
- filename: loopfour-workflows-api-openapi.yml
  format: yaml
  label: Loopfour Workflows API
  slug: loopfour-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loopfour.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 13 09:44:45 2027 GMT
  host: loopfour.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Loopfour Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loopfour, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Loopfour
provider_slug: loopfour
slug: loopfour-domain-security
source_filename: loopfour-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loopfour.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:44:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: loopfour.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loopfour/security/loopfour-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance Automation
- AI Agents
- Accounts Receivable
- Revenue Recognition
- Financial Close
- ERP Integration
- MCP
---
