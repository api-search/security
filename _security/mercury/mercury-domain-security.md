---
api_specs:
- filename: mercury-webhooks-asyncapi.yml
  format: yaml
  label: Mercury Webhooks API
  slug: webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/mercury/asyncapi/mercury-webhooks-asyncapi.yml
- filename: mercury-accounts-api-openapi.yml
  format: yaml
  label: Mercury Accounts API
  slug: mercury-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercury/openapi/mercury-accounts-api-openapi.yml
- filename: mercury-cards-api-openapi.yml
  format: yaml
  label: Mercury Cards API
  slug: mercury-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercury/openapi/mercury-cards-api-openapi.yml
- filename: mercury-payments-api-openapi.yml
  format: yaml
  label: Mercury Payments API
  slug: mercury-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercury/openapi/mercury-payments-api-openapi.yml
- filename: mercury-recipients-api-openapi.yml
  format: yaml
  label: Mercury Recipients API
  slug: mercury-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercury/openapi/mercury-recipients-api-openapi.yml
- filename: mercury-statements-api-openapi.yml
  format: yaml
  label: Mercury Statements API
  slug: mercury-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercury/openapi/mercury-statements-api-openapi.yml
- filename: mercury-transactions-api-openapi.yml
  format: yaml
  label: Mercury Transactions API
  slug: mercury-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercury/openapi/mercury-transactions-api-openapi.yml
- filename: mercury-treasury-api-openapi.yml
  format: yaml
  label: Mercury Treasury API
  slug: mercury-treasury-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercury/openapi/mercury-treasury-api-openapi.yml
- filename: mercury-webhooks-api-openapi.yml
  format: yaml
  label: Mercury Webhooks API
  slug: mercury-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercury/openapi/mercury-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mercury.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - docusign
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Feb 15 05:27:31 2027 GMT
  host: mercury.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 01:32:50 2027 GMT
  host: docs.mercury.com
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
- cert_expires: Jan 20 06:22:10 2027 GMT
  host: api.mercury.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mercury Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mercury, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Mercury
provider_slug: mercury
slug: mercury-domain-security
source_filename: mercury-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mercury.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 05:27:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.mercury.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 01:32:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mercury.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 06:22:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mercury.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0\
  \ issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mercury/security/mercury-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Banking
- Fintech
- Startups
- Treasury
- Payments
---
