---
api_specs:
- filename: boldsign-branding-api-openapi.yml
  format: yaml
  label: BoldSign Branding API
  slug: boldsign-branding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-branding-api-openapi.yml
- filename: boldsign-contacts-api-openapi.yml
  format: yaml
  label: BoldSign Contacts API
  slug: boldsign-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-contacts-api-openapi.yml
- filename: boldsign-custom-field-api-openapi.yml
  format: yaml
  label: BoldSign Custom Field API
  slug: boldsign-custom-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-custom-field-api-openapi.yml
- filename: boldsign-document-api-openapi.yml
  format: yaml
  label: BoldSign Document API
  slug: boldsign-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-document-api-openapi.yml
- filename: boldsign-groupcontacts-api-openapi.yml
  format: yaml
  label: BoldSign GroupContacts API
  slug: boldsign-groupcontacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-groupcontacts-api-openapi.yml
- filename: boldsign-identity-verification-api-openapi.yml
  format: yaml
  label: BoldSign Identity Verification API
  slug: boldsign-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-identity-verification-api-openapi.yml
- filename: boldsign-plan-api-openapi.yml
  format: yaml
  label: BoldSign Plan API
  slug: boldsign-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-plan-api-openapi.yml
- filename: boldsign-sender-identities-api-openapi.yml
  format: yaml
  label: BoldSign Sender Identities API
  slug: boldsign-sender-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-sender-identities-api-openapi.yml
- filename: boldsign-teams-api-openapi.yml
  format: yaml
  label: BoldSign Teams API
  slug: boldsign-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-teams-api-openapi.yml
- filename: boldsign-template-api-openapi.yml
  format: yaml
  label: BoldSign Template API
  slug: boldsign-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-template-api-openapi.yml
- filename: boldsign-user-api-openapi.yml
  format: yaml
  label: BoldSign User API
  slug: boldsign-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldsign/openapi/boldsign-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: boldsign.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Jan 16 23:59:59 2027 GMT
  host: boldsign.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 16 23:59:59 2027 GMT
  host: developers.boldsign.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 16 23:59:59 2027 GMT
  host: api.boldsign.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BoldSign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BoldSign, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: BoldSign
provider_slug: boldsign
slug: boldsign-domain-security
source_filename: boldsign-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boldsign.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.boldsign.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.boldsign.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: boldsign.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  -\
  \ 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boldsign/security/boldsign-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- E-Signature
- Document Management
- Embedded Signing
- Webhook
- Templates
- Identity Verification
- Compliance
---
