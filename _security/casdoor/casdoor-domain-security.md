---
api_specs:
- filename: openapi.yaml
  format: yaml
  label: Casdoor REST API
  slug: casdoor-rest-api
  spec_type: OpenAPI
  url: https://door.casdoor.com/swagger/
- filename: casdoor-applications-api-openapi.yml
  format: yaml
  label: Casdoor Applications API
  slug: casdoor-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casdoor/openapi/casdoor-applications-api-openapi.yml
- filename: casdoor-authentication-api-openapi.yml
  format: yaml
  label: Casdoor Authentication API
  slug: casdoor-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casdoor/openapi/casdoor-authentication-api-openapi.yml
- filename: casdoor-oidc-api-openapi.yml
  format: yaml
  label: Casdoor OIDC API
  slug: casdoor-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casdoor/openapi/casdoor-oidc-api-openapi.yml
- filename: casdoor-organizations-api-openapi.yml
  format: yaml
  label: Casdoor Organizations API
  slug: casdoor-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casdoor/openapi/casdoor-organizations-api-openapi.yml
- filename: casdoor-permissions-api-openapi.yml
  format: yaml
  label: Casdoor Permissions API
  slug: casdoor-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casdoor/openapi/casdoor-permissions-api-openapi.yml
- filename: casdoor-roles-api-openapi.yml
  format: yaml
  label: Casdoor Roles API
  slug: casdoor-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casdoor/openapi/casdoor-roles-api-openapi.yml
- filename: casdoor-users-api-openapi.yml
  format: yaml
  label: Casdoor Users API
  slug: casdoor-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casdoor/openapi/casdoor-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: casdoor.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: casdoor.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 16:40:20 2027 GMT
  host: casdoor.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 10:48:30 2027 GMT
  host: casdoor.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 16:33:01 2027 GMT
  host: door.casdoor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Casdoor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Casdoor, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Casdoor
provider_slug: casdoor
slug: casdoor-domain-security
source_filename: casdoor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: casdoor.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:40:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: casdoor.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:48:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: door.casdoor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:33:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: casdoor.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: casdoor.ai\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/casdoor/security/casdoor-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Authentication
- Authorization
- Identity and Access Management
- Identity
- LDAP
- MCP
- MFA
- OAuth
- OpenID Connect
- Open Source
- Passkeys
- SAML
- SCIM
- SSO
- WebAuthn
- Identity Federation
---
