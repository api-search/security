---
api_specs:
- filename: agent-utils-dev-cron-api-openapi.yml
  format: yaml
  label: Agent Utils Cron API
  slug: agent-utils-dev-cron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-cron-api-openapi.yml
- filename: agent-utils-dev-dates-api-openapi.yml
  format: yaml
  label: Agent Utils Dates API
  slug: agent-utils-dev-dates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-dates-api-openapi.yml
- filename: agent-utils-dev-demo-api-openapi.yml
  format: yaml
  label: Agent Utils Demo API
  slug: agent-utils-dev-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-demo-api-openapi.yml
- filename: agent-utils-dev-email-api-openapi.yml
  format: yaml
  label: Agent Utils Email API
  slug: agent-utils-dev-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-email-api-openapi.yml
- filename: agent-utils-dev-eol-api-openapi.yml
  format: yaml
  label: Agent Utils Eol API
  slug: agent-utils-dev-eol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-eol-api-openapi.yml
- filename: agent-utils-dev-github-actions-api-openapi.yml
  format: yaml
  label: Agent Utils Github Actions API
  slug: agent-utils-dev-github-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-github-actions-api-openapi.yml
- filename: agent-utils-dev-llm-api-openapi.yml
  format: yaml
  label: Agent Utils Llm API
  slug: agent-utils-dev-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-llm-api-openapi.yml
- filename: agent-utils-dev-npm-api-openapi.yml
  format: yaml
  label: Agent Utils Npm API
  slug: agent-utils-dev-npm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-npm-api-openapi.yml
- filename: agent-utils-dev-postgres-api-openapi.yml
  format: yaml
  label: Agent Utils Postgres API
  slug: agent-utils-dev-postgres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-postgres-api-openapi.yml
- filename: agent-utils-dev-robots-txt-api-openapi.yml
  format: yaml
  label: Agent Utils Robots.txt API
  slug: agent-utils-dev-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-robots-txt-api-openapi.yml
- filename: agent-utils-dev-unicode-api-openapi.yml
  format: yaml
  label: Agent Utils Unicode API
  slug: agent-utils-dev-unicode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-unicode-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agent-utils.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 19:55:33 2027 GMT
  host: agent-utils.dev
  hsts: false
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
name: Agent Utils Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Utils, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Agent Utils
provider_slug: agent-utils-dev
slug: agent-utils-dev-domain-security
source_filename: agent-utils-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agent-utils.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 19:55:33 2027 GMT\n  hsts: false\ndomains:\n- domain: agent-utils.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agent-utils-dev/security/agent-utils-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Agents
- MCP
- x402
- Developer Tools
- Linting
- Security
- Utilities
- Pay-per-call
---
