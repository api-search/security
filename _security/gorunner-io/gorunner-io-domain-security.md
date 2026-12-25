---
api_specs:
- filename: gorunner-io-connections-api-openapi.yml
  format: yaml
  label: GoRunner Connections API
  slug: gorunner-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-connections-api-openapi.yml
- filename: gorunner-io-editor-internals-api-openapi.yml
  format: yaml
  label: GoRunner Editor Internals API
  slug: gorunner-io-editor-internals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-editor-internals-api-openapi.yml
- filename: gorunner-io-embed-accounts-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: accounts API'
  slug: gorunner-io-embed-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-accounts-api-openapi.yml
- filename: gorunner-io-embed-ai-apps-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: AI apps API'
  slug: gorunner-io-embed-ai-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-ai-apps-api-openapi.yml
- filename: gorunner-io-embed-people-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: people API'
  slug: gorunner-io-embed-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-people-api-openapi.yml
- filename: gorunner-io-embed-product-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: product API'
  slug: gorunner-io-embed-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-product-api-openapi.yml
- filename: gorunner-io-embed-sign-in-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: sign-in API'
  slug: gorunner-io-embed-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-sign-in-api-openapi.yml
- filename: gorunner-io-folders-api-openapi.yml
  format: yaml
  label: GoRunner Folders API
  slug: gorunner-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-folders-api-openapi.yml
- filename: gorunner-io-lifecycle-api-openapi.yml
  format: yaml
  label: GoRunner Lifecycle API
  slug: gorunner-io-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-lifecycle-api-openapi.yml
- filename: gorunner-io-pieces-api-openapi.yml
  format: yaml
  label: GoRunner Pieces API
  slug: gorunner-io-pieces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-pieces-api-openapi.yml
- filename: gorunner-io-runs-api-openapi.yml
  format: yaml
  label: GoRunner Runs API
  slug: gorunner-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-runs-api-openapi.yml
- filename: gorunner-io-service-api-openapi.yml
  format: yaml
  label: GoRunner Service API
  slug: gorunner-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-service-api-openapi.yml
- filename: gorunner-io-templates-api-openapi.yml
  format: yaml
  label: GoRunner Templates API
  slug: gorunner-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-templates-api-openapi.yml
- filename: gorunner-io-workflows-api-openapi.yml
  format: yaml
  label: GoRunner Workflows API
  slug: gorunner-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gorunner.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  4 17:10:40 2027 GMT
  host: gorunner.io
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
name: GoRunner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoRunner, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GoRunner
provider_slug: gorunner-io
slug: gorunner-io-domain-security
source_filename: gorunner-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gorunner.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:10:40 2027 GMT\n  hsts: false\ndomains:\n- domain: gorunner.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gorunner-io/security/gorunner-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Workflow Automation
- AI Agents
- MCP
- Integrations
- Low Code
- Self-Hosted
- Developer Tools
---
