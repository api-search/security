---
api_specs:
- filename: securitize-apac-api-openapi.yml
  format: yaml
  label: Securitize APAC API
  slug: securitize-apac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitize/openapi/securitize-apac-api-openapi.yml
- filename: securitize-domains-api-openapi.yml
  format: yaml
  label: Securitize Domains API
  slug: securitize-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitize/openapi/securitize-domains-api-openapi.yml
- filename: securitize-health-check-api-openapi.yml
  format: yaml
  label: Securitize Health Check API
  slug: securitize-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitize/openapi/securitize-health-check-api-openapi.yml
- filename: securitize-travel-rule-api-openapi.yml
  format: yaml
  label: Securitize Travel Rule API
  slug: securitize-travel-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitize/openapi/securitize-travel-rule-api-openapi.yml
- filename: securitize-webhooks-api-openapi.yml
  format: yaml
  label: Securitize Webhooks API
  slug: securitize-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitize/openapi/securitize-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: securitize.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Jan  8 23:59:59 2027 GMT
  host: securitize.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 19:33:32 2027 GMT
  host: sec-connect-api-docs.securitize.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May 15 23:59:59 2027 GMT
  host: sec-id-api.securitize.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Securitize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Securitize, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Securitize
provider_slug: securitize
slug: securitize-domain-security
source_filename: securitize-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: securitize.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sec-connect-api-docs.securitize.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:33:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sec-id-api.securitize.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: securitize.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  -\
  \ slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/securitize/security/securitize-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Tokenization
- Digital Securities
- Real World Assets
- Capital Markets
- Fund Administration
- Transfer Agent
- KYC
- AML
- Identity Verification
- Blockchain
- Broker-Dealer
- Private Credit
- MCP
- Webhook
---
