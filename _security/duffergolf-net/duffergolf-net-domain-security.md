---
api_specs:
- filename: duffergolf-net-a2a-api-openapi.yml
  format: yaml
  label: Duffer Golf A2a API
  slug: duffergolf-net-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffergolf-net/openapi/duffergolf-net-a2a-api-openapi.yml
- filename: duffergolf-net-auth-md-api-openapi.yml
  format: yaml
  label: Duffer Golf Auth.md API
  slug: duffergolf-net-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffergolf-net/openapi/duffergolf-net-auth-md-api-openapi.yml
- filename: duffergolf-net-manifest-webmanifest-api-openapi.yml
  format: yaml
  label: Duffer Golf Manifest.webmanifest API
  slug: duffergolf-net-manifest-webmanifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffergolf-net/openapi/duffergolf-net-manifest-webmanifest-api-openapi.yml
- filename: duffergolf-net-mcp-api-openapi.yml
  format: yaml
  label: Duffer Golf MCP API
  slug: duffergolf-net-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffergolf-net/openapi/duffergolf-net-mcp-api-openapi.yml
- filename: duffergolf-net-well-known-api-openapi.yml
  format: yaml
  label: Duffer Golf .well Known API
  slug: duffergolf-net-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duffergolf-net/openapi/duffergolf-net-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: duffergolf.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 17:31:25 2027 GMT
  host: duffergolf.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: Duffer Golf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Duffer Golf, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Duffer Golf
provider_slug: duffergolf-net
slug: duffergolf-net-domain-security
source_filename: duffergolf-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: duffergolf.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 17:31:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: duffergolf.net\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/duffergolf-net/security/duffergolf-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Golf
- Simulator
- Hardware
- E-Commerce
---
