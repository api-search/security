---
api_specs:
- filename: setix-dev-bootstrap-api-openapi.yml
  format: yaml
  label: Setix Ltd Bootstrap API
  slug: setix-dev-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/setix-dev/openapi/setix-dev-bootstrap-api-openapi.yml
- filename: setix-dev-invoke-api-openapi.yml
  format: yaml
  label: Setix Ltd Invoke API
  slug: setix-dev-invoke-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/setix-dev/openapi/setix-dev-invoke-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:usman@setix.ai"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: setix.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 11:01:23 2027 GMT
  host: setix.dev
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
- host: mcp.setix.dev
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Setix Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Setix Ltd, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Setix Ltd
provider_slug: setix-dev
slug: setix-dev-domain-security
source_filename: setix-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: setix.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:01:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.setix.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: setix.dev\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:usman@setix.ai\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/setix-dev/security/setix-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- Commerce
- Protocol
- MCP
- Web4.0
---
