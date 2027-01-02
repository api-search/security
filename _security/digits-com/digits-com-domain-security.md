---
api_specs:
- filename: digits-com-chart-of-accounts-api-openapi.yml
  format: yaml
  label: Digits Chart of Accounts API
  slug: digits-com-chart-of-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-chart-of-accounts-api-openapi.yml
- filename: digits-com-connections-api-openapi.yml
  format: yaml
  label: Digits Connections API
  slug: digits-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-connections-api-openapi.yml
- filename: digits-com-financial-statements-api-openapi.yml
  format: yaml
  label: Digits Financial Statements API
  slug: digits-com-financial-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-financial-statements-api-openapi.yml
- filename: digits-com-organizations-api-openapi.yml
  format: yaml
  label: Digits Organizations API
  slug: digits-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-organizations-api-openapi.yml
- filename: digits-com-parties-api-openapi.yml
  format: yaml
  label: Digits Parties API
  slug: digits-com-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-parties-api-openapi.yml
- filename: digits-com-sources-api-openapi.yml
  format: yaml
  label: Digits Sources API
  slug: digits-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-sources-api-openapi.yml
- filename: digits-com-transactions-api-openapi.yml
  format: yaml
  label: Digits Transactions API
  slug: digits-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-transactions-api-openapi.yml
- filename: digits-com-webhooks-api-openapi.yml
  format: yaml
  label: Digits Webhooks API
  slug: digits-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-webhooks-api-openapi.yml
- filename: digits-com-llms-txt-api-openapi.yml
  format: yaml
  label: Digits Llms.txt API
  slug: digits-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-llms-txt-api-openapi.yml
- filename: digits-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: Digits Sitemap.xml API
  slug: digits-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-sitemap-xml-api-openapi.yml
- filename: digits-com-well-known-api-openapi.yml
  format: yaml
  label: Digits .well Known API
  slug: digits-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digits-com/openapi/digits-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazontrust.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: digits.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Jan 27 19:00:15 2027 GMT
  host: digits.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 20:49:41 2027 GMT
  host: developer.digits.com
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
- cert_expires: Jan 25 19:33:22 2027 GMT
  host: connect.digits.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Digits Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Digits, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Digits
provider_slug: digits-com
slug: digits-com-domain-security
source_filename: digits-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: digits.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:00:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.digits.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 20:49:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: connect.digits.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:33:22 2027 GMT\n  hsts: null\ndomains:\n- domain: digits.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issuewild \"\
  letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/digits-com/security/digits-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Accounting
- Bookkeeping
- Finance
- General Ledger
- Artificial Intelligence
- Fintech
---
