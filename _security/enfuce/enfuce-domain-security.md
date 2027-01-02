---
api_specs:
- filename: enfuce-authorisation-request-api-api-openapi.yml
  format: yaml
  label: Enfuce Authorisation Request API
  slug: enfuce-authorisation-request-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enfuce/openapi/enfuce-authorisation-request-api-api-openapi.yml
- filename: enfuce-create-card-api-openapi.yml
  format: yaml
  label: Enfuce Create Card API
  slug: enfuce-create-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enfuce/openapi/enfuce-create-card-api-openapi.yml
- filename: enfuce-create-pin-control-access-token-api-openapi.yml
  format: yaml
  label: Enfuce Create PIN Control access token API
  slug: enfuce-create-pin-control-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enfuce/openapi/enfuce-create-pin-control-access-token-api-openapi.yml
- filename: enfuce-get-card-api-openapi.yml
  format: yaml
  label: Enfuce Get card API
  slug: enfuce-get-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enfuce/openapi/enfuce-get-card-api-openapi.yml
- filename: enfuce-get-card-payment-info-api-openapi.yml
  format: yaml
  label: Enfuce Get Card Payment Info API
  slug: enfuce-get-card-payment-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enfuce/openapi/enfuce-get-card-payment-info-api-openapi.yml
- filename: enfuce-get-plastic-manufacturing-history-api-openapi.yml
  format: yaml
  label: Enfuce Get plastic manufacturing history API
  slug: enfuce-get-plastic-manufacturing-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enfuce/openapi/enfuce-get-plastic-manufacturing-history-api-openapi.yml
- filename: enfuce-update-card-api-openapi.yml
  format: yaml
  label: Enfuce Update card API
  slug: enfuce-update-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enfuce/openapi/enfuce-update-card-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: enfuce.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - cisco
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb 20 13:59:50 2027 GMT
  host: enfuce.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 07:59:36 2027 GMT
  host: docs.enfuce.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Enfuce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enfuce, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Enfuce
provider_slug: enfuce
slug: enfuce-domain-security
source_filename: enfuce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: enfuce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 13:59:50 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: docs.enfuce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:59:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: enfuce.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enfuce/security/enfuce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Card Issuing
- Fintech
- API Platform
- A2A
---
