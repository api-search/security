---
api_specs:
- filename: affirm-transactions-api-openapi.yml
  format: yaml
  label: Affirm Transactions API
  slug: affirm-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affirm/openapi/affirm-transactions-api-openapi.yml
- filename: affirm-authorization-api-openapi.yml
  format: yaml
  label: Affirm Authorization API
  slug: affirm-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affirm/openapi/affirm-authorization-api-openapi.yml
- filename: affirm-cards-api-openapi.yml
  format: yaml
  label: Affirm Cards API
  slug: affirm-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affirm/openapi/affirm-cards-api-openapi.yml
- filename: affirm-checkouts-api-openapi.yml
  format: yaml
  label: Affirm Checkouts API
  slug: affirm-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affirm/openapi/affirm-checkouts-api-openapi.yml
- filename: affirm-disputes-api-openapi.yml
  format: yaml
  label: Affirm Disputes API
  slug: affirm-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affirm/openapi/affirm-disputes-api-openapi.yml
- filename: affirm-promos-api-openapi.yml
  format: yaml
  label: Affirm Promos API
  slug: affirm-promos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affirm/openapi/affirm-promos-api-openapi.yml
- filename: affirm-settlement-events-api-openapi.yml
  format: yaml
  label: Affirm Settlement Events API
  slug: affirm-settlement-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affirm/openapi/affirm-settlement-events-api-openapi.yml
- filename: affirm-transaction-events-api-openapi.yml
  format: yaml
  label: Affirm Transaction Events API
  slug: affirm-transaction-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affirm/openapi/affirm-transaction-events-api-openapi.yml
- filename: affirm-transactions-api-openapi.yml
  format: yaml
  label: Affirm Transactions API
  slug: affirm-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affirm/openapi/affirm-transactions-api-openapi.yml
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
  domain: affirm.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar  5 07:50:23 2027 GMT
  host: www.affirm.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 15:15:21 2027 GMT
  host: docs.affirm.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 07:50:23 2027 GMT
  host: api.affirm.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Affirm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Affirm, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Affirm
provider_slug: affirm
slug: affirm-domain-security
source_filename: affirm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.affirm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 07:50:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: docs.affirm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:15:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.affirm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 07:50:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: affirm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/affirm/security/affirm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Buy Now Pay Later
- Lending
- Payments
- Consumer
- Agentic Commerce
- Consumer Finance
---
