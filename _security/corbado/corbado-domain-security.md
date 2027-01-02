---
api_specs:
- filename: corbado-exports-api-openapi.yml
  format: yaml
  label: Corbado Exports API
  slug: corbado-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corbado/openapi/corbado-exports-api-openapi.yml
- filename: corbado-identifiers-api-openapi.yml
  format: yaml
  label: Corbado Identifiers API
  slug: corbado-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corbado/openapi/corbado-identifiers-api-openapi.yml
- filename: corbado-passkeyevents-api-openapi.yml
  format: yaml
  label: Corbado PasskeyEvents API
  slug: corbado-passkeyevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corbado/openapi/corbado-passkeyevents-api-openapi.yml
- filename: corbado-passkeys-api-openapi.yml
  format: yaml
  label: Corbado Passkeys API
  slug: corbado-passkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corbado/openapi/corbado-passkeys-api-openapi.yml
- filename: corbado-sessions-api-openapi.yml
  format: yaml
  label: Corbado Sessions API
  slug: corbado-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corbado/openapi/corbado-sessions-api-openapi.yml
- filename: corbado-users-api-openapi.yml
  format: yaml
  label: Corbado Users API
  slug: corbado-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corbado/openapi/corbado-users-api-openapi.yml
- filename: corbado-connect-tokens-api-openapi.yml
  format: yaml
  label: Corbado Connect Tokens API
  slug: corbado-connect-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corbado/openapi/corbado-connect-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: corbado.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - google
  - twilio
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: corbado.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 05:10:39 2027 GMT
  host: www.corbado.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 16:06:09 2027 GMT
  host: docs.corbado.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: backendapi.corbado.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Corbado Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Corbado, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Corbado
provider_slug: corbado
slug: corbado-domain-security
source_filename: corbado-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.corbado.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:10:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.corbado.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 16:06:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: backendapi.corbado.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: corbado.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - google\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: corbado.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corbado/security/corbado-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- Passkeys
- WebAuthn
- Passwordless
- CIAM
- Identity
---
