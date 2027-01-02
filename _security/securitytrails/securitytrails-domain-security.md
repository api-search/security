---
api_specs:
- filename: securitytrails-assets-api-openapi.yml
  format: yaml
  label: SecurityTrails Assets API
  slug: securitytrails-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-assets-api-openapi.yml
- filename: securitytrails-company-api-openapi.yml
  format: yaml
  label: SecurityTrails Company API
  slug: securitytrails-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-company-api-openapi.yml
- filename: securitytrails-downloads-api-openapi.yml
  format: yaml
  label: SecurityTrails Downloads API
  slug: securitytrails-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-downloads-api-openapi.yml
- filename: securitytrails-exposures-api-openapi.yml
  format: yaml
  label: SecurityTrails Exposures API
  slug: securitytrails-exposures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-exposures-api-openapi.yml
- filename: securitytrails-project-api-openapi.yml
  format: yaml
  label: SecurityTrails Project API
  slug: securitytrails-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-project-api-openapi.yml
- filename: securitytrails-reports-api-openapi.yml
  format: yaml
  label: SecurityTrails Reports API
  slug: securitytrails-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-reports-api-openapi.yml
- filename: securitytrails-reports-async-api-openapi.yml
  format: yaml
  label: SecurityTrails Reports Async API
  slug: securitytrails-reports-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-reports-async-api-openapi.yml
- filename: securitytrails-rules-api-openapi.yml
  format: yaml
  label: SecurityTrails Rules API
  slug: securitytrails-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-rules-api-openapi.yml
- filename: securitytrails-signatures-api-openapi.yml
  format: yaml
  label: SecurityTrails Signatures API
  slug: securitytrails-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-signatures-api-openapi.yml
- filename: securitytrails-tagging-api-openapi.yml
  format: yaml
  label: SecurityTrails Tagging API
  slug: securitytrails-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-tagging-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: securitytrails.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 05:49:56 2027 GMT
  host: securitytrails.com
  hsts: null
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
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: api.securitytrails.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SecurityTrails Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SecurityTrails, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SecurityTrails
provider_slug: securitytrails
slug: securitytrails-domain-security
source_filename: securitytrails-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: securitytrails.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:49:56 2027 GMT\n  hsts: null\n- host: api.securitytrails.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: securitytrails.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/securitytrails/security/securitytrails-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Security
- Public APIs
- API
- Cyber Threat Intelligence
- Security Data
- Attack Surface Intelligence
- DNS
- WHOIS - Security - Public APIs
---
