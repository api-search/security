---
api_specs:
- filename: signnow-authentication-api-openapi.yml
  format: yaml
  label: SignNow Authentication API
  slug: signnow-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-authentication-api-openapi.yml
- filename: signnow-documents-api-openapi.yml
  format: yaml
  label: SignNow Documents API
  slug: signnow-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-documents-api-openapi.yml
- filename: signnow-envelopes-api-openapi.yml
  format: yaml
  label: SignNow Envelopes API
  slug: signnow-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-envelopes-api-openapi.yml
- filename: signnow-signing-api-openapi.yml
  format: yaml
  label: SignNow Signing API
  slug: signnow-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-signing-api-openapi.yml
- filename: signnow-templates-api-openapi.yml
  format: yaml
  label: SignNow Templates API
  slug: signnow-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-templates-api-openapi.yml
- filename: signnow-users-api-openapi.yml
  format: yaml
  label: SignNow Users API
  slug: signnow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-users-api-openapi.yml
- filename: signnow-webhooks-api-openapi.yml
  format: yaml
  label: SignNow Webhooks API
  slug: signnow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: signnow.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
  - miro
hosts:
- cert_expires: Mar  6 17:53:00 2027 GMT
  host: www.signnow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 17:53:00 2027 GMT
  host: docs.signnow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 17:53:00 2027 GMT
  host: api.signnow.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SignNow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SignNow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SignNow
provider_slug: signnow
slug: signnow-domain-security
source_filename: signnow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.signnow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 17:53:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.signnow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 17:53:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.signnow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 17:53:00 2027 GMT\n  hsts: null\ndomains:\n- domain: signnow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signnow/security/signnow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- Document Management
- Workflow Automation
---
