---
api_specs:
- filename: idme-applications-openapi-generated.yml
  format: yaml
  label: ID.me applications API
  slug: applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idme/openapi/_ae-authored/idme-applications-openapi-generated.yml
- filename: idme-core-openapi-generated.yml
  format: yaml
  label: ID.me core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idme/openapi/_ae-authored/idme-core-openapi-generated.yml
- filename: idme-document-passback-openapi-generated.yml
  format: yaml
  label: ID.me document passback API
  slug: document-passback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idme/openapi/_ae-authored/idme-document-passback-openapi-generated.yml
- filename: idme-services-openapi-generated.yml
  format: yaml
  label: ID.me services API
  slug: services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idme/openapi/_ae-authored/idme-services-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "amazon.com; cansignhttpexchanges=yes"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org; cansignhttpexchanges=yes"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: id.me
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: www.id.me
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 19:59:16 2027 GMT
  host: docs.id.me
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.id.me
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ID.me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ID.me, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ID.me
provider_slug: idme
slug: idme-domain-security
source_filename: idme-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.id.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\n- host: docs.id.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:59:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.id.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: id.me\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"amazon.com; cansignhttpexchanges=yes\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org; cansignhttpexchanges=yes\"\n  - 0 issue \"pki.goog;\
  \ cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/idme/security/idme-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Identity
- Identity Verification
- Authentication
- OpenID Connect
- OAuth
- SAML
- SSO
- Digital Identity
- KYC
- Fraud Prevention
- Government
- Identity Federation
---
