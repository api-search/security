---
api_specs:
- filename: passport-me-analytics-api-openapi.yml
  format: yaml
  label: Passport.Me Analytics API
  slug: passport-me-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-analytics-api-openapi.yml
- filename: passport-me-discovery-api-openapi.yml
  format: yaml
  label: Passport.Me Discovery API
  slug: passport-me-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-discovery-api-openapi.yml
- filename: passport-me-mcp-api-openapi.yml
  format: yaml
  label: Passport.Me MCP API
  slug: passport-me-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-mcp-api-openapi.yml
- filename: passport-me-oauth-api-openapi.yml
  format: yaml
  label: Passport.Me OAuth API
  slug: passport-me-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-oauth-api-openapi.yml
- filename: passport-me-session-api-openapi.yml
  format: yaml
  label: Passport.Me Session API
  slug: passport-me-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-session-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: passport.me
    published: true
  dnssec: true
  dnssec_validated: true
  domain: passport.me
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 17:50:56 2027 GMT
  host: passport.me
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
- cert_expires: Feb 25 16:35:46 2027 GMT
  host: mcp.passport.me
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Passport.Me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Passport.Me, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Passport.Me
provider_slug: passport-me
slug: passport-me-domain-security
source_filename: passport-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: passport.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:50:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.passport.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:35:46 2027 GMT\n  hsts: null\ndomains:\n- domain: passport.me\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: passport.me\n      alpn:\n      - h2\n\
  \    agents: []\n"
source_yaml_url: https://artifacts.apis.io/passport-me/security/passport-me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Identity
- Authentication
- Artificial Intelligence
- Data Integration
- Privacy
---
