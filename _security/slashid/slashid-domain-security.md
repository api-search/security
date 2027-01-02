---
api_specs:
- filename: slashid-identity-management-api-openapi.yml
  format: yaml
  label: SlashID Identity Management API
  slug: slashid-identity-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashid/openapi/slashid-identity-management-api-openapi.yml
- filename: slashid-oidc-discovery-api-openapi.yml
  format: yaml
  label: SlashID OIDC discovery API
  slug: slashid-oidc-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashid/openapi/slashid-oidc-discovery-api-openapi.yml
- filename: slashid-organization-sso-config-api-openapi.yml
  format: yaml
  label: SlashID Organization SSO config API
  slug: slashid-organization-sso-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashid/openapi/slashid-organization-sso-config-api-openapi.yml
- filename: slashid-organization-webhooks-api-openapi.yml
  format: yaml
  label: SlashID Organization Webhooks API
  slug: slashid-organization-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashid/openapi/slashid-organization-webhooks-api-openapi.yml
- filename: slashid-super-admin-management-api-openapi.yml
  format: yaml
  label: SlashID Super Admin Management API
  slug: slashid-super-admin-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashid/openapi/slashid-super-admin-management-api-openapi.yml
- filename: slashid-tokens-api-openapi.yml
  format: yaml
  label: SlashID Tokens API
  slug: slashid-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashid/openapi/slashid-tokens-api-openapi.yml
- filename: slashid-workflows-api-openapi.yml
  format: yaml
  label: SlashID Workflows API
  slug: slashid-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashid/openapi/slashid-workflows-api-openapi.yml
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
  domain: slashid.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: slashid.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb  8 21:50:03 2027 GMT
  host: www.slashid.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 04:00:20 2027 GMT
  host: developer.slashid.dev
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
- cert_expires: Mar  5 13:49:10 2027 GMT
  host: api.slashid.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SlashID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SlashID, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SlashID
provider_slug: slashid
slug: slashid-domain-security
source_filename: slashid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.slashid.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:50:03 2027 GMT\n  hsts: false\n- host: developer.slashid.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:00:20 2027 GMT\n  hsts: null\n- host: api.slashid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:49:10 2027 GMT\n  hsts: null\ndomains:\n- domain: slashid.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: slashid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slashid/security/slashid-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Identity
- Authentication
- Passwordless
- MFA
- Passkeys
- User Management
- CIAM
- OAuth
- OpenID Connect
- SSO
- RBAC
- Security
---
