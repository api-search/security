---
api_specs:
- filename: openid-connect-authentication-api-openapi.yml
  format: yaml
  label: OpenID Connect Authentication API
  slug: openid-connect-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openid-connect/openapi/openid-connect-authentication-api-openapi.yml
- filename: openid-connect-discovery-api-openapi.yml
  format: yaml
  label: OpenID Connect Discovery API
  slug: openid-connect-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openid-connect/openapi/openid-connect-discovery-api-openapi.yml
- filename: openid-connect-jwks-api-openapi.yml
  format: yaml
  label: OpenID Connect JWKS API
  slug: openid-connect-jwks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openid-connect/openapi/openid-connect-jwks-api-openapi.yml
- filename: openid-connect-session-api-openapi.yml
  format: yaml
  label: OpenID Connect Session API
  slug: openid-connect-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openid-connect/openapi/openid-connect-session-api-openapi.yml
- filename: openid-connect-token-api-openapi.yml
  format: yaml
  label: OpenID Connect Token API
  slug: openid-connect-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openid-connect/openapi/openid-connect-token-api-openapi.yml
- filename: openid-connect-user-info-api-openapi.yml
  format: yaml
  label: OpenID Connect User Info API
  slug: openid-connect-user-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openid-connect/openapi/openid-connect-user-info-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: openid.net
  spf: true
hosts:
- cert_expires: Sep  5 11:30:22 2026 GMT
  host: openid.net
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenID Connect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenID Connect, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenID Connect
provider_slug: openid-connect
slug: openid-connect-domain-security
source_filename: openid-connect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openid.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Sep  5 11:30:22 2026 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: openid.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/openid-connect/security/openid-connect-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- Identity
- JWT
- OAuth
- OpenID Connect
---
