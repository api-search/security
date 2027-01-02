---
api_specs:
- filename: 123formbuilder-accounts-api-openapi.yml
  format: yaml
  label: 123FormBuilder Accounts API
  slug: 123formbuilder-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/123formbuilder/openapi/123formbuilder-accounts-api-openapi.yml
- filename: 123formbuilder-forms-api-openapi.yml
  format: yaml
  label: 123FormBuilder Forms API
  slug: 123formbuilder-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/123formbuilder/openapi/123formbuilder-forms-api-openapi.yml
- filename: 123formbuilder-groups-api-openapi.yml
  format: yaml
  label: 123FormBuilder Groups API
  slug: 123formbuilder-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/123formbuilder/openapi/123formbuilder-groups-api-openapi.yml
- filename: 123formbuilder-login-api-openapi.yml
  format: yaml
  label: 123FormBuilder Login API
  slug: 123formbuilder-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/123formbuilder/openapi/123formbuilder-login-api-openapi.yml
- filename: 123formbuilder-users-api-openapi.yml
  format: yaml
  label: 123FormBuilder Users API
  slug: 123formbuilder-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/123formbuilder/openapi/123formbuilder-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 123formbuilder.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 09:12:06 2027 GMT
  host: www.123formbuilder.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: api.123formbuilder.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: eu-api.123formbuilder.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 123FormBuilder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 123FormBuilder, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 123FormBuilder
provider_slug: 123formbuilder
slug: 123formbuilder-domain-security
source_filename: 123formbuilder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.123formbuilder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:12:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.123formbuilder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: null\n- host: eu-api.123formbuilder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: 123formbuilder.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/123formbuilder/security/123formbuilder-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Online Forms
- Form Builder
- Surveys
- Workflows
- Data Collection
- Submissions
- Webhook
- HIPAA
- GDPR
- Payments
---
