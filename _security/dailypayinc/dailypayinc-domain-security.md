---
api_specs:
- filename: dailypayinc-accounts-api-openapi.yml
  format: yaml
  label: Dailypayinc Accounts API
  slug: dailypayinc-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-accounts-api-openapi.yml
- filename: dailypayinc-card-tokenization-api-openapi.yml
  format: yaml
  label: Dailypayinc Card Tokenization API
  slug: dailypayinc-card-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-card-tokenization-api-openapi.yml
- filename: dailypayinc-health-api-openapi.yml
  format: yaml
  label: Dailypayinc Health API
  slug: dailypayinc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-health-api-openapi.yml
- filename: dailypayinc-jobs-api-openapi.yml
  format: yaml
  label: Dailypayinc Jobs API
  slug: dailypayinc-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-jobs-api-openapi.yml
- filename: dailypayinc-organizations-api-openapi.yml
  format: yaml
  label: Dailypayinc Organizations API
  slug: dailypayinc-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-organizations-api-openapi.yml
- filename: dailypayinc-paychecks-api-openapi.yml
  format: yaml
  label: Dailypayinc Paychecks API
  slug: dailypayinc-paychecks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-paychecks-api-openapi.yml
- filename: dailypayinc-people-api-openapi.yml
  format: yaml
  label: Dailypayinc People API
  slug: dailypayinc-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-people-api-openapi.yml
- filename: dailypayinc-transfers-api-openapi.yml
  format: yaml
  label: Dailypayinc Transfers API
  slug: dailypayinc-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-transfers-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: equityzen.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dailypay.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - postman
  - slack
  - twilio
hosts:
- cert_expires: Jun 13 23:59:59 2027 GMT
  host: equityzen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 06:51:32 2027 GMT
  host: developer.dailypay.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: api.dailypay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dailypayinc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dailypayinc, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dailypayinc
provider_slug: dailypayinc
slug: dailypayinc-domain-security
source_filename: dailypayinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equityzen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:59:59 2027 GMT\n  hsts: null\n- host: developer.dailypay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 06:51:32 2027 GMT\n  hsts: false\n- host: api.dailypay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: equityzen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: dailypay.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - slack\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dailypayinc/security/dailypayinc-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
