---
api_specs:
- filename: squillo-connectors-api-openapi.yml
  format: yaml
  label: Squillo Connectors API
  slug: squillo-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squillo/openapi/squillo-connectors-api-openapi.yml
- filename: squillo-executions-api-openapi.yml
  format: yaml
  label: Squillo Executions API
  slug: squillo-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squillo/openapi/squillo-executions-api-openapi.yml
- filename: squillo-variables-api-openapi.yml
  format: yaml
  label: Squillo Variables API
  slug: squillo-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squillo/openapi/squillo-variables-api-openapi.yml
- filename: squillo-workflows-api-openapi.yml
  format: yaml
  label: Squillo Workflows API
  slug: squillo-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squillo/openapi/squillo-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild ";"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: squillo.io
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
hosts:
- cert_expires: Jan 27 22:21:50 2027 GMT
  host: squillo.io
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
- host: api.squillo.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Squillo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Squillo, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Squillo
provider_slug: squillo
slug: squillo-domain-security
source_filename: squillo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: squillo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 22:21:50 2027 GMT\n  hsts: false\n- host: api.squillo.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: squillo.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \";\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/squillo/security/squillo-domain-security.yml
summary_line: TLSv1.3
tags:
- Integration Platform
- Automation
- Workflows
- No-Code
- IT Process Automation
- Software As A Utility
---
