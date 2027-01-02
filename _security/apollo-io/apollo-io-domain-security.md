---
api_specs:
- filename: apollo-io-enrichment-api-openapi.yml
  format: yaml
  label: Apollo.io Enrichment API
  slug: apollo-io-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-enrichment-api-openapi.yml
- filename: apollo-io-search-api-openapi.yml
  format: yaml
  label: Apollo.io Search API
  slug: apollo-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-search-api-openapi.yml
- filename: apollo-io-accounts-api-openapi.yml
  format: yaml
  label: Apollo.io Accounts API
  slug: apollo-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-accounts-api-openapi.yml
- filename: apollo-io-contacts-api-openapi.yml
  format: yaml
  label: Apollo.io Contacts API
  slug: apollo-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-contacts-api-openapi.yml
- filename: apollo-io-deals-api-openapi.yml
  format: yaml
  label: Apollo.io Deals API
  slug: apollo-io-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-deals-api-openapi.yml
- filename: apollo-io-sequences-api-openapi.yml
  format: yaml
  label: Apollo.io Sequences API
  slug: apollo-io-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-sequences-api-openapi.yml
- filename: apollo-io-emailer-messages-api-openapi.yml
  format: yaml
  label: Apollo.io Emailer Messages API
  slug: apollo-io-emailer-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-emailer-messages-api-openapi.yml
- filename: apollo-io-tasks-api-openapi.yml
  format: yaml
  label: Apollo.io Tasks API
  slug: apollo-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-tasks-api-openapi.yml
- filename: apollo-io-calls-api-openapi.yml
  format: yaml
  label: Apollo.io Calls API
  slug: apollo-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-calls-api-openapi.yml
- filename: apollo-io-conversations-api-openapi.yml
  format: yaml
  label: Apollo.io Conversations API
  slug: apollo-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-conversations-api-openapi.yml
- filename: apollo-io-analytics-api-openapi.yml
  format: yaml
  label: Apollo.io Analytics API
  slug: apollo-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-analytics-api-openapi.yml
- filename: apollo-io-fields-api-openapi.yml
  format: yaml
  label: Apollo.io Fields API
  slug: apollo-io-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-fields-api-openapi.yml
- filename: apollo-io-miscellaneous-api-openapi.yml
  format: yaml
  label: Apollo.io Miscellaneous API
  slug: apollo-io-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-miscellaneous-api-openapi.yml
- filename: apollo-io-users-api-openapi.yml
  format: yaml
  label: Apollo.io Users API
  slug: apollo-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-io/openapi/apollo-io-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apollo.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - postman
  - slack
  - stripe
  - zoom
hosts:
- cert_expires: Mar  7 12:57:07 2027 GMT
  host: www.apollo.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 13:23:18 2027 GMT
  host: docs.apollo.io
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
- cert_expires: Mar  7 12:57:07 2027 GMT
  host: api.apollo.io
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Apollo.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apollo.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Apollo.io
provider_slug: apollo-io
slug: apollo-io-domain-security
source_filename: apollo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apollo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:57:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.apollo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:23:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.apollo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:57:07 2027 GMT\n  hsts: null\ndomains:\n- domain: apollo.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - slack\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apollo-io/security/apollo-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sales Intelligence
- Prospecting
- Engagement
- B2B Data
- Data Enrichment
- CRM
- Sales Engagement
- Conversation Intelligence
- MCP
- Software-as-a-Service
- People Search
- Company Search
- Agents
- Go-To-Market
- Artificial Intelligence
- B2B Sales
- Lead Generation
- Sales Platform
---
