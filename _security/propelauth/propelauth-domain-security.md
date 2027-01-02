---
api_specs:
- filename: propelauth-api-keys-api-openapi.yml
  format: yaml
  label: PropelAuth End-User API Keys API
  slug: propelauth-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-api-keys-api-openapi.yml
- filename: propelauth-access-tokens-api-openapi.yml
  format: yaml
  label: PropelAuth Access Tokens API
  slug: propelauth-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-access-tokens-api-openapi.yml
- filename: propelauth-discovery-api-openapi.yml
  format: yaml
  label: PropelAuth Discovery API
  slug: propelauth-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-discovery-api-openapi.yml
- filename: propelauth-dynamic-client-registration-api-openapi.yml
  format: yaml
  label: PropelAuth Dynamic Client Registration API
  slug: propelauth-dynamic-client-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-dynamic-client-registration-api-openapi.yml
- filename: propelauth-employees-api-openapi.yml
  format: yaml
  label: PropelAuth Employees API
  slug: propelauth-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-employees-api-openapi.yml
- filename: propelauth-invites-api-openapi.yml
  format: yaml
  label: PropelAuth Invites API
  slug: propelauth-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-invites-api-openapi.yml
- filename: propelauth-magic-links-api-openapi.yml
  format: yaml
  label: PropelAuth Magic Links API
  slug: propelauth-magic-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-magic-links-api-openapi.yml
- filename: propelauth-mcp-oauth-2-1-api-openapi.yml
  format: yaml
  label: PropelAuth MCP OAuth 2.1 API
  slug: propelauth-mcp-oauth-2-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-mcp-oauth-2-1-api-openapi.yml
- filename: propelauth-members-api-openapi.yml
  format: yaml
  label: PropelAuth Members API
  slug: propelauth-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-members-api-openapi.yml
- filename: propelauth-metadata-api-openapi.yml
  format: yaml
  label: PropelAuth Metadata API
  slug: propelauth-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-metadata-api-openapi.yml
- filename: propelauth-migration-api-openapi.yml
  format: yaml
  label: PropelAuth Migration API
  slug: propelauth-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-migration-api-openapi.yml
- filename: propelauth-organizations-api-openapi.yml
  format: yaml
  label: PropelAuth Organizations API
  slug: propelauth-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-organizations-api-openapi.yml
- filename: propelauth-role-mappings-api-openapi.yml
  format: yaml
  label: PropelAuth Role Mappings API
  slug: propelauth-role-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-role-mappings-api-openapi.yml
- filename: propelauth-sessions-api-openapi.yml
  format: yaml
  label: PropelAuth Sessions API
  slug: propelauth-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-sessions-api-openapi.yml
- filename: propelauth-usage-api-openapi.yml
  format: yaml
  label: PropelAuth Usage API
  slug: propelauth-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-usage-api-openapi.yml
- filename: propelauth-users-api-openapi.yml
  format: yaml
  label: PropelAuth Users API
  slug: propelauth-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-users-api-openapi.yml
- filename: propelauth-validation-api-openapi.yml
  format: yaml
  label: PropelAuth Validation API
  slug: propelauth-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-validation-api-openapi.yml
- filename: propelauth-oauth2-api-openapi.yml
  format: yaml
  label: PropelAuth O Auth2 API
  slug: propelauth-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelauth/openapi/propelauth-oauth2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: propelauth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 16 23:39:06 2027 GMT
  host: www.propelauth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 15:22:41 2027 GMT
  host: docs.propelauth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PropelAuth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PropelAuth, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PropelAuth
provider_slug: propelauth
slug: propelauth-domain-security
source_filename: propelauth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.propelauth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:39:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.propelauth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 15:22:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: propelauth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propelauth/security/propelauth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- Identity
- B2B
- Multi-Tenancy
- Authorization
- RBAC
- SSO
- SCIM
- MCP
- APIKeys
- Identity Federation
---
