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
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: true
  domain: passport.me
  spf: false
hosts:
- cert_expires: Jan  4 17:05:22 2027 GMT
  host: passport.me
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Passport.Me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Passport.Me, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Passport.Me
provider_slug: passport-me
slug: passport-me-domain-security
source_filename: passport-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: passport.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 17:05:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: passport.me\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/passport-me/security/passport-me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Identity
- Authentication
- Artificial Intelligence
- Data Integration
- Privacy
---
