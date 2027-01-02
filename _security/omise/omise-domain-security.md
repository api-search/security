---
api_specs:
- filename: omise-account-api-openapi.yml
  format: yaml
  label: Omise Account API
  slug: omise-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-account-api-openapi.yml
- filename: omise-cards-api-openapi.yml
  format: yaml
  label: Omise Cards API
  slug: omise-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-cards-api-openapi.yml
- filename: omise-charges-api-openapi.yml
  format: yaml
  label: Omise Charges API
  slug: omise-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-charges-api-openapi.yml
- filename: omise-customers-api-openapi.yml
  format: yaml
  label: Omise Customers API
  slug: omise-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-customers-api-openapi.yml
- filename: omise-disputes-api-openapi.yml
  format: yaml
  label: Omise Disputes API
  slug: omise-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-disputes-api-openapi.yml
- filename: omise-events-api-openapi.yml
  format: yaml
  label: Omise Events API
  slug: omise-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-events-api-openapi.yml
- filename: omise-links-api-openapi.yml
  format: yaml
  label: Omise Links API
  slug: omise-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-links-api-openapi.yml
- filename: omise-recipients-api-openapi.yml
  format: yaml
  label: Omise Recipients API
  slug: omise-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-recipients-api-openapi.yml
- filename: omise-refunds-api-openapi.yml
  format: yaml
  label: Omise Refunds API
  slug: omise-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-refunds-api-openapi.yml
- filename: omise-schedules-api-openapi.yml
  format: yaml
  label: Omise Schedules API
  slug: omise-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-schedules-api-openapi.yml
- filename: omise-sources-api-openapi.yml
  format: yaml
  label: Omise Sources API
  slug: omise-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-sources-api-openapi.yml
- filename: omise-tokens-api-openapi.yml
  format: yaml
  label: Omise Tokens API
  slug: omise-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-tokens-api-openapi.yml
- filename: omise-transfers-api-openapi.yml
  format: yaml
  label: Omise Transfers API
  slug: omise-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omise/openapi/omise-transfers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@omise.co"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: omise.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - slack
hosts:
- cert_expires: Feb 11 03:21:45 2027 GMT
  host: www.omise.co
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
- cert_expires: Feb  9 03:11:08 2027 GMT
  host: omise.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: docs.omise.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Omise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Omise, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Omise
provider_slug: omise
slug: omise-domain-security
source_filename: omise-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.omise.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:21:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: omise.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:11:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.omise.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: omise.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@omise.co\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/omise/security/omise-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Gateway
- Thailand
- Southeast Asia
- Charges
- Tokens
- Sources
- Prompt Pay
- Cards
- Fintech
---
