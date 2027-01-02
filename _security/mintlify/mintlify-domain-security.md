---
api_specs:
- filename: mintlify-agent-api-openapi.yml
  format: yaml
  label: Mintlify Agent API
  slug: mintlify-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintlify/openapi/mintlify-agent-api-openapi.yml
- filename: mintlify-analytics-api-openapi.yml
  format: yaml
  label: Mintlify Analytics API
  slug: mintlify-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintlify/openapi/mintlify-analytics-api-openapi.yml
- filename: mintlify-assistant-api-openapi.yml
  format: yaml
  label: Mintlify Assistant API
  slug: mintlify-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintlify/openapi/mintlify-assistant-api-openapi.yml
- filename: mintlify-update-api-openapi.yml
  format: yaml
  label: Mintlify Update API
  slug: mintlify-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintlify/openapi/mintlify-update-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mintlify.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Jan 25 17:10:42 2027 GMT
  host: www.mintlify.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 22:57:27 2027 GMT
  host: api.mintlify.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mintlify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mintlify, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mintlify
provider_slug: mintlify
slug: mintlify-domain-security
source_filename: mintlify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mintlify.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:10:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mintlify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 22:57:27 2027 GMT\n  hsts: null\ndomains:\n- domain: mintlify.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mintlify/security/mintlify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Documentation
- API Documentation
- Developer Portal
- MCP
- AI Assistant
- Docs as Code
---
