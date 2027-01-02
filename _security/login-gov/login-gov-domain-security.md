---
api_specs:
- filename: login-gov-authentication-api-openapi.yml
  format: yaml
  label: Login.gov Authentication API
  slug: login-gov-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/login-gov/openapi/login-gov-authentication-api-openapi.yml
- filename: login-gov-authorization-api-openapi.yml
  format: yaml
  label: Login.gov Authorization API
  slug: login-gov-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/login-gov/openapi/login-gov-authorization-api-openapi.yml
- filename: login-gov-discovery-api-openapi.yml
  format: yaml
  label: Login.gov Discovery API
  slug: login-gov-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/login-gov/openapi/login-gov-discovery-api-openapi.yml
- filename: login-gov-logout-api-openapi.yml
  format: yaml
  label: Login.gov Logout API
  slug: login-gov-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/login-gov/openapi/login-gov-logout-api-openapi.yml
- filename: login-gov-metadata-api-openapi.yml
  format: yaml
  label: Login.gov Metadata API
  slug: login-gov-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/login-gov/openapi/login-gov-metadata-api-openapi.yml
- filename: login-gov-token-api-openapi.yml
  format: yaml
  label: Login.gov Token API
  slug: login-gov-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/login-gov/openapi/login-gov-token-api-openapi.yml
- filename: login-gov-user-info-api-openapi.yml
  format: yaml
  label: Login.gov User Info API
  slug: login-gov-user-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/login-gov/openapi/login-gov-user-info-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@login.gov"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: login.gov
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 10:21:13 2027 GMT
  host: www.login.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 13:21:31 2027 GMT
  host: developers.login.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: secure.login.gov
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Login.gov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Login.gov, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Login.gov
provider_slug: login-gov
slug: login-gov-domain-security
source_filename: login-gov-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.login.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 10:21:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.login.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:21:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: secure.login.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: login.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:security@login.gov\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/login-gov/security/login-gov-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Government
- Federal
- GSA
- Identity
- Authentication
- SSO
- OpenID Connect
- SAML
- IAL2
- AAL2
- Identity Federation
---
