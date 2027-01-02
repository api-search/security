---
api_specs:
- filename: composio-auth-configs-api-openapi.yml
  format: yaml
  label: Composio Auth Configs API
  slug: composio-auth-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-auth-configs-api-openapi.yml
- filename: composio-authentication-api-openapi.yml
  format: yaml
  label: Composio Authentication API
  slug: composio-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-authentication-api-openapi.yml
- filename: composio-cli-api-openapi.yml
  format: yaml
  label: Composio CLI API
  slug: composio-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-cli-api-openapi.yml
- filename: composio-cli-authentication-api-openapi.yml
  format: yaml
  label: Composio CLI Authentication API
  slug: composio-cli-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-cli-authentication-api-openapi.yml
- filename: composio-connected-accounts-api-openapi.yml
  format: yaml
  label: Composio Connected Accounts API
  slug: composio-connected-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-connected-accounts-api-openapi.yml
- filename: composio-files-api-openapi.yml
  format: yaml
  label: Composio Files API
  slug: composio-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-files-api-openapi.yml
- filename: composio-logs-api-openapi.yml
  format: yaml
  label: Composio Logs API
  slug: composio-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-logs-api-openapi.yml
- filename: composio-mcp-api-openapi.yml
  format: yaml
  label: Composio MCP API
  slug: composio-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-mcp-api-openapi.yml
- filename: composio-migration-api-openapi.yml
  format: yaml
  label: Composio Migration API
  slug: composio-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-migration-api-openapi.yml
- filename: composio-organization-management-api-openapi.yml
  format: yaml
  label: Composio Organization Management API
  slug: composio-organization-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-organization-management-api-openapi.yml
- filename: composio-projects-api-openapi.yml
  format: yaml
  label: Composio Projects API
  slug: composio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-projects-api-openapi.yml
- filename: composio-tool-router-api-openapi.yml
  format: yaml
  label: Composio Tool Router API
  slug: composio-tool-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-tool-router-api-openapi.yml
- filename: composio-toolkits-api-openapi.yml
  format: yaml
  label: Composio Toolkits API
  slug: composio-toolkits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-toolkits-api-openapi.yml
- filename: composio-tools-api-openapi.yml
  format: yaml
  label: Composio Tools API
  slug: composio-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-tools-api-openapi.yml
- filename: composio-triggers-api-openapi.yml
  format: yaml
  label: Composio Triggers API
  slug: composio-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-triggers-api-openapi.yml
- filename: composio-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Composio Webhook Endpoints API
  slug: composio-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-webhook-endpoints-api-openapi.yml
- filename: composio-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Composio Webhook Subscriptions API
  slug: composio-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-webhook-subscriptions-api-openapi.yml
- filename: composio-api-keys-api-openapi.yml
  format: yaml
  label: Composio API Keys API
  slug: composio-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-api-keys-api-openapi.yml
- filename: composio-organization-api-openapi.yml
  format: yaml
  label: Composio Organization API
  slug: composio-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/composio/openapi/composio-organization-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazontrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: composio.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - slack
  - zoom
hosts:
- cert_expires: Jan 28 06:08:42 2027 GMT
  host: www.composio.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 06:08:42 2027 GMT
  host: app.composio.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 18:06:01 2027 GMT
  host: docs.composio.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Composio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Composio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Composio
provider_slug: composio
slug: composio-domain-security
source_filename: composio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.composio.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:08:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.composio.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:08:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.composio.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 18:06:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: composio.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazontrust.com\"\
  \n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/composio/security/composio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Authentication
- Integration
- MCP
- OAuth
- Sandbox
- Tools
- Triggers
- Unified API
- Webhook
---
