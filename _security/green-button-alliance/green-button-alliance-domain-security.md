---
api_specs:
- filename: green-button-alliance-applicationinformation-api-openapi.yml
  format: yaml
  label: Green Button Alliance Application Information API
  slug: green-button-alliance-applicationinformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-button-alliance/openapi/green-button-alliance-applicationinformation-api-openapi.yml
- filename: green-button-alliance-authorization-api-openapi.yml
  format: yaml
  label: Green Button Alliance Authorization API
  slug: green-button-alliance-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-button-alliance/openapi/green-button-alliance-authorization-api-openapi.yml
- filename: green-button-alliance-batch-api-openapi.yml
  format: yaml
  label: Green Button Alliance Batch API
  slug: green-button-alliance-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-button-alliance/openapi/green-button-alliance-batch-api-openapi.yml
- filename: green-button-alliance-datacustodian-integration-api-openapi.yml
  format: yaml
  label: Green Button Alliance DataCustodian Integration API
  slug: green-button-alliance-datacustodian-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-button-alliance/openapi/green-button-alliance-datacustodian-integration-api-openapi.yml
- filename: green-button-alliance-oauth2-client-management-api-openapi.yml
  format: yaml
  label: Green Button Alliance OAuth2 Client Management API
  slug: green-button-alliance-oauth2-client-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-button-alliance/openapi/green-button-alliance-oauth2-client-management-api-openapi.yml
- filename: green-button-alliance-oauth2-standard-api-openapi.yml
  format: yaml
  label: Green Button Alliance OAuth2 Standard API
  slug: green-button-alliance-oauth2-standard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-button-alliance/openapi/green-button-alliance-oauth2-standard-api-openapi.yml
- filename: green-button-alliance-oidc-api-openapi.yml
  format: yaml
  label: Green Button Alliance OIDC API
  slug: green-button-alliance-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-button-alliance/openapi/green-button-alliance-oidc-api-openapi.yml
- filename: green-button-alliance-usagepoint-api-openapi.yml
  format: yaml
  label: Green Button Alliance Usage Point API
  slug: green-button-alliance-usagepoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-button-alliance/openapi/green-button-alliance-usagepoint-api-openapi.yml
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
  domain: greenbuttonalliance.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sni.cloudflaressl.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: greenbuttondata.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: www.greenbuttonalliance.org
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 02:07:12 2027 GMT
  host: services.greenbuttondata.org
  hsts: false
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
- cert_expires: Jan 24 21:27:54 2027 GMT
  host: sandbox.greenbuttonalliance.org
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Green Button Alliance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Green Button Alliance, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Green Button Alliance
provider_slug: green-button-alliance
slug: green-button-alliance-domain-security
source_filename: green-button-alliance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.greenbuttonalliance.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: services.greenbuttondata.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 02:07:12 2027 GMT\n  hsts: false\n- host: sandbox.greenbuttonalliance.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:27:54 2027 GMT\n  hsts: null\ndomains:\n- domain: greenbuttonalliance.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: greenbuttondata.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sni.cloudflaressl.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/green-button-alliance/security/green-button-alliance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- United States
- Utilities
- Electricity
- Gas
- Water
- Smart Metering
- Green Button
- ESPI
- Standards Body
- Certification
- Consumer Energy Data
---
