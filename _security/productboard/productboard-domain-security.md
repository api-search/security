---
api_specs:
- filename: productboard-api-reference
  format: yaml
  label: Productboard Public API
  slug: public-api
  spec_type: Postman
  url: https://www.postman.com/pb-stargate/productboard-public-api/documentation/cpzbdpj/productboard-api-reference
- filename: productboard-entities-api-openapi.yml
  format: yaml
  label: Productboard Entities API
  slug: productboard-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productboard/openapi/productboard-entities-api-openapi.yml
- filename: productboard-entity-field-values-api-openapi.yml
  format: yaml
  label: Productboard Entity Field Values API
  slug: productboard-entity-field-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productboard/openapi/productboard-entity-field-values-api-openapi.yml
- filename: productboard-entity-relationships-api-openapi.yml
  format: yaml
  label: Productboard Entity Relationships API
  slug: productboard-entity-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productboard/openapi/productboard-entity-relationships-api-openapi.yml
- filename: productboard-jira-integrations-api-openapi.yml
  format: yaml
  label: Productboard Jira Integrations API
  slug: productboard-jira-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productboard/openapi/productboard-jira-integrations-api-openapi.yml
- filename: productboard-members-api-openapi.yml
  format: yaml
  label: Productboard Members API
  slug: productboard-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productboard/openapi/productboard-members-api-openapi.yml
- filename: productboard-note-relationships-api-openapi.yml
  format: yaml
  label: Productboard Note Relationships API
  slug: productboard-note-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productboard/openapi/productboard-note-relationships-api-openapi.yml
- filename: productboard-notes-api-openapi.yml
  format: yaml
  label: Productboard Notes API
  slug: productboard-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productboard/openapi/productboard-notes-api-openapi.yml
- filename: productboard-plugin-integrations-api-openapi.yml
  format: yaml
  label: Productboard Plugin Integrations API
  slug: productboard-plugin-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productboard/openapi/productboard-plugin-integrations-api-openapi.yml
- filename: productboard-teams-api-openapi.yml
  format: yaml
  label: Productboard Teams API
  slug: productboard-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productboard/openapi/productboard-teams-api-openapi.yml
- filename: productboard-webhooks-api-openapi.yml
  format: yaml
  label: Productboard Webhooks API
  slug: productboard-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productboard/openapi/productboard-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: productboard.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar  3 02:44:39 2027 GMT
  host: www.productboard.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 04:35:12 2027 GMT
  host: developer.productboard.com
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
- cert_expires: Feb  6 11:14:45 2027 GMT
  host: api.productboard.com
  hsts: null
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
name: Productboard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Productboard, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Productboard
provider_slug: productboard
slug: productboard-domain-security
source_filename: productboard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.productboard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:44:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.productboard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 04:35:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.productboard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:14:45 2027 GMT\n  hsts: null\ndomains:\n- domain: productboard.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com;\
  \ cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/productboard/security/productboard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Product Management
- Roadmapping
- Customer Feedback
- Prioritization
- Product Operations
---
