---
api_specs:
- filename: getpept-io-agents-api-openapi.yml
  format: yaml
  label: getpept Agents API
  slug: getpept-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpept-io/openapi/getpept-io-agents-api-openapi.yml
- filename: getpept-io-data-api-openapi.yml
  format: yaml
  label: getpept Data API
  slug: getpept-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpept-io/openapi/getpept-io-data-api-openapi.yml
- filename: getpept-io-guides-api-openapi.yml
  format: yaml
  label: getpept Guides API
  slug: getpept-io-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpept-io/openapi/getpept-io-guides-api-openapi.yml
- filename: getpept-io-markdown-api-openapi.yml
  format: yaml
  label: getpept Markdown API
  slug: getpept-io-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpept-io/openapi/getpept-io-markdown-api-openapi.yml
- filename: getpept-io-mcp-api-openapi.yml
  format: yaml
  label: getpept MCP API
  slug: getpept-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getpept-io/openapi/getpept-io-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getpept.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 20 13:38:56 2027 GMT
  host: getpept.io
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
name: getpept Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for getpept, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: getpept
provider_slug: getpept-io
slug: getpept-io-domain-security
source_filename: getpept-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getpept.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 13:38:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getpept.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getpept-io/security/getpept-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Peptide Therapy
- Clinics
- Directory
- Open Data
- Search
- MCP
- A2A
- Pricing Transparency
---
