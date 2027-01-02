---
api_specs:
- filename: turva-dev-acp-api-openapi.yml
  format: yaml
  label: Turva.dev Acp API
  slug: turva-dev-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-acp-api-openapi.yml
- filename: turva-dev-agent-api-openapi.yml
  format: yaml
  label: Turva.dev Agent API
  slug: turva-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-agent-api-openapi.yml
- filename: turva-dev-auth-md-api-openapi.yml
  format: yaml
  label: Turva.dev Auth.md API
  slug: turva-dev-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-auth-md-api-openapi.yml
- filename: turva-dev-llms-full-txt-api-openapi.yml
  format: yaml
  label: Turva.dev Llms Full.txt API
  slug: turva-dev-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-llms-full-txt-api-openapi.yml
- filename: turva-dev-llms-txt-api-openapi.yml
  format: yaml
  label: Turva.dev Llms.txt API
  slug: turva-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-llms-txt-api-openapi.yml
- filename: turva-dev-llms-txt-validator-api-openapi.yml
  format: yaml
  label: Turva.dev Llms Txt Validator API
  slug: turva-dev-llms-txt-validator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-llms-txt-validator-api-openapi.yml
- filename: turva-dev-markdown-parity-check-api-openapi.yml
  format: yaml
  label: Turva.dev Markdown Parity Check API
  slug: turva-dev-markdown-parity-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-markdown-parity-check-api-openapi.yml
- filename: turva-dev-message-send-api-openapi.yml
  format: yaml
  label: Turva.dev Message:send API
  slug: turva-dev-message-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-message-send-api-openapi.yml
- filename: turva-dev-oauth-api-openapi.yml
  format: yaml
  label: Turva.dev OAuth API
  slug: turva-dev-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-oauth-api-openapi.yml
- filename: turva-dev-sitemap-xml-api-openapi.yml
  format: yaml
  label: Turva.dev Sitemap.xml API
  slug: turva-dev-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-sitemap-xml-api-openapi.yml
- filename: turva-dev-tasks-api-openapi.yml
  format: yaml
  label: Turva.dev Tasks API
  slug: turva-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-tasks-api-openapi.yml
- filename: turva-dev-turva-dev-agent-api-api-openapi.yml
  format: yaml
  label: Turva.dev Turva.dev Agent API
  slug: turva-dev-turva-dev-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-turva-dev-agent-api-api-openapi.yml
- filename: turva-dev-well-known-api-openapi.yml
  format: yaml
  label: Turva.dev .well Known API
  slug: turva-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-well-known-api-openapi.yml
- filename: turva-dev-x402-api-openapi.yml
  format: yaml
  label: Turva.dev X402 API
  slug: turva-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:info@turva.dev"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: turva.dev
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 03:11:30 2027 GMT
  host: turva.dev
  hsts: true
  hsts_max_age: 31536000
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
name: Turva.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turva.dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Turva.dev
provider_slug: turva-dev
slug: turva-dev-domain-security
source_filename: turva-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turva.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 03:11:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: turva.dev\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:info@turva.dev\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turva-dev/security/turva-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Audit
- AI Agent Readiness
- Security Testing
- Implementation
- Advisory
---
