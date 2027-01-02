---
api_specs:
- filename: spring-security-authorization-api-openapi.yml
  format: yaml
  label: Spring Security Authorization API
  slug: spring-security-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-security/openapi/spring-security-authorization-api-openapi.yml
- filename: spring-security-client-management-api-openapi.yml
  format: yaml
  label: Spring Security Client Management API
  slug: spring-security-client-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-security/openapi/spring-security-client-management-api-openapi.yml
- filename: spring-security-device-api-openapi.yml
  format: yaml
  label: Spring Security Device API
  slug: spring-security-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-security/openapi/spring-security-device-api-openapi.yml
- filename: spring-security-discovery-api-openapi.yml
  format: yaml
  label: Spring Security Discovery API
  slug: spring-security-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-security/openapi/spring-security-discovery-api-openapi.yml
- filename: spring-security-keys-api-openapi.yml
  format: yaml
  label: Spring Security Keys API
  slug: spring-security-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-security/openapi/spring-security-keys-api-openapi.yml
- filename: spring-security-openid-connect-api-openapi.yml
  format: yaml
  label: Spring Security OpenID Connect API
  slug: spring-security-openid-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-security/openapi/spring-security-openid-connect-api-openapi.yml
- filename: spring-security-session-api-openapi.yml
  format: yaml
  label: Spring Security Session API
  slug: spring-security-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-security/openapi/spring-security-session-api-openapi.yml
- filename: spring-security-token-api-openapi.yml
  format: yaml
  label: Spring Security Token API
  slug: spring-security-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spring-security/openapi/spring-security-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:spring-administration.pdl@broadcom.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spring.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: spring.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: docs.spring.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Spring Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spring Security, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Spring Security
provider_slug: spring-security
slug: spring-security-domain-security
source_filename: spring-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spring.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.spring.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: spring.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:spring-administration.pdl@broadcom.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spring-security/security/spring-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Authentication
- Authorization
- Java
- JWT
- OAuth
- OpenID Connect
- SAML
- Security
- Spring Framework
- Identity Federation
---
