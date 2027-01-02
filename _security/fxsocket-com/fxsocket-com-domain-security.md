---
api_specs:
- filename: fxsocket-com-platform-api-openapi.yml
  format: yaml
  label: FxSocket Platform API
  slug: fxsocket-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxsocket-com/openapi/fxsocket-com-platform-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fxsocket.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Mar  9 04:40:50 2027 GMT
  host: fxsocket.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 08:18:19 2027 GMT
  host: mcp.fxsocket.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 04:06:19 2027 GMT
  host: api.fxsocket.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FxSocket Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FxSocket, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FxSocket
provider_slug: fxsocket-com
slug: fxsocket-com-domain-security
source_filename: fxsocket-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fxsocket.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 04:40:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.fxsocket.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 08:18:19 2027 GMT\n  hsts: null\n- host: api.fxsocket.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:06:19 2027 GMT\n  hsts: null\ndomains:\n- domain: fxsocket.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fxsocket-com/security/fxsocket-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Trading
- Cloud
- Meta Trader
- C Trader
- MCP
---
