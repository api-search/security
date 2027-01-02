---
api_specs:
- filename: onelogin-apps-api-openapi.yml
  format: yaml
  label: OneLogin Apps API
  slug: onelogin-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onelogin/openapi/onelogin-apps-api-openapi.yml
- filename: onelogin-mfa-api-openapi.yml
  format: yaml
  label: OneLogin MFA API
  slug: onelogin-mfa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onelogin/openapi/onelogin-mfa-api-openapi.yml
- filename: onelogin-roles-api-openapi.yml
  format: yaml
  label: OneLogin Roles API
  slug: onelogin-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onelogin/openapi/onelogin-roles-api-openapi.yml
- filename: onelogin-saml-api-openapi.yml
  format: yaml
  label: OneLogin SAML API
  slug: onelogin-saml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onelogin/openapi/onelogin-saml-api-openapi.yml
- filename: onelogin-users-api-openapi.yml
  format: yaml
  label: OneLogin Users API
  slug: onelogin-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onelogin/openapi/onelogin-users-api-openapi.yml
- filename: onelogin-oauth-api-openapi.yml
  format: yaml
  label: OneLogin O Auth API
  slug: onelogin-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onelogin/openapi/onelogin-oauth-api-openapi.yml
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
  domain: onelogin.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: May  7 23:59:59 2027 GMT
  host: www.onelogin.com
  hsts: true
  hsts_max_age: 14400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: developers.onelogin.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: <subdomain>.onelogin.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OneLogin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OneLogin, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OneLogin
provider_slug: onelogin
slug: onelogin-domain-security
source_filename: onelogin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.onelogin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 14400\n- host: developers.onelogin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: false\n- host: <subdomain>.onelogin.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: onelogin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/onelogin/security/onelogin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity
- Identity and Access Management
- SSO
- Multi-Factor Authentication
- SAML
- OAuth
- Identity Federation
- Authentication
---
