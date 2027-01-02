---
api_specs:
- filename: heyform-auth-api-openapi.yml
  format: yaml
  label: HeyForm Auth API
  slug: heyform-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyform/openapi/heyform-auth-api-openapi.yml
- filename: heyform-config-api-openapi.yml
  format: yaml
  label: HeyForm Config API
  slug: heyform-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyform/openapi/heyform-config-api-openapi.yml
- filename: heyform-forms-api-openapi.yml
  format: yaml
  label: HeyForm Forms API
  slug: heyform-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyform/openapi/heyform-forms-api-openapi.yml
- filename: heyform-images-api-openapi.yml
  format: yaml
  label: HeyForm Images API
  slug: heyform-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyform/openapi/heyform-images-api-openapi.yml
- filename: heyform-submissions-api-openapi.yml
  format: yaml
  label: HeyForm Submissions API
  slug: heyform-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyform/openapi/heyform-submissions-api-openapi.yml
- filename: heyform-upload-api-openapi.yml
  format: yaml
  label: HeyForm Upload API
  slug: heyform-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyform/openapi/heyform-upload-api-openapi.yml
- filename: heyform-graph-ql-api-openapi.yml
  format: yaml
  label: HeyForm Graph QL API
  slug: heyform-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyform/openapi/heyform-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: heyform.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - hubspot
hosts:
- cert_expires: Feb 13 16:25:38 2027 GMT
  host: heyform.net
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
- cert_expires: Feb 10 22:59:03 2027 GMT
  host: docs.heyform.net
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
- host: api.heyform.net
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HeyForm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HeyForm, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HeyForm
provider_slug: heyform
slug: heyform-domain-security
source_filename: heyform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heyform.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 16:25:38 2027 GMT\n  hsts: false\n- host: docs.heyform.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:59:03 2027 GMT\n  hsts: false\n- host: api.heyform.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: heyform.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - ahrefs\n  - google\n  - hubspot\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heyform/security/heyform-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Forms
- Surveys
- Quizzes
- Polls
- Conversational Forms
- Open Source
- Webhook
- No-Code
- Form Builder
- Self-Hosted
---
