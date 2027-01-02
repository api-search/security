---
api_specs:
- filename: honeybook-projects-api-openapi.yml
  format: yaml
  label: HoneyBook Projects API
  slug: honeybook-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-projects-api-openapi.yml
- filename: honeybook-contacts-api-openapi.yml
  format: yaml
  label: HoneyBook Contacts API
  slug: honeybook-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-contacts-api-openapi.yml
- filename: honeybook-pipeline-api-openapi.yml
  format: yaml
  label: HoneyBook Pipeline API
  slug: honeybook-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-pipeline-api-openapi.yml
- filename: honeybook-workspaces-api-openapi.yml
  format: yaml
  label: HoneyBook Workspaces API
  slug: honeybook-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-workspaces-api-openapi.yml
- filename: honeybook-companies-api-openapi.yml
  format: yaml
  label: HoneyBook Companies API
  slug: honeybook-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-companies-api-openapi.yml
- filename: honeybook-event-types-api-openapi.yml
  format: yaml
  label: HoneyBook Event types API
  slug: honeybook-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-event-types-api-openapi.yml
- filename: honeybook-inquiries-api-openapi.yml
  format: yaml
  label: HoneyBook Inquiries API
  slug: honeybook-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-inquiries-api-openapi.yml
- filename: honeybook-projecttypes-api-openapi.yml
  format: yaml
  label: HoneyBook Project Types API
  slug: honeybook-projecttypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-projecttypes-api-openapi.yml
- filename: honeybook-webhooks-api-openapi.yml
  format: yaml
  label: HoneyBook Webhooks API
  slug: honeybook-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-webhooks-api-openapi.yml
- filename: honeybook-custom-fields-api-openapi.yml
  format: yaml
  label: HoneyBook Custom Fields API
  slug: honeybook-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-custom-fields-api-openapi.yml
- filename: honeybook-lead-sources-api-openapi.yml
  format: yaml
  label: HoneyBook Lead Sources API
  slug: honeybook-lead-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-lead-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: honeybook.com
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
  - docusign
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
  - twilio
  - zoom
hosts:
- cert_expires: Feb  8 15:21:05 2027 GMT
  host: www.honeybook.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 17:01:35 2027 GMT
  host: help.honeybook.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 17 09:36:21 2027 GMT
  host: api.honeybook.com
  hsts: true
  hsts_max_age: 15552000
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
name: HoneyBook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HoneyBook, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: HoneyBook
provider_slug: honeybook
slug: honeybook-domain-security
source_filename: honeybook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.honeybook.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:21:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: help.honeybook.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:01:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.honeybook.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 09:36:21 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: honeybook.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n\
  \  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/honeybook/security/honeybook-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- CRM
- Clientflow
- Proposals
- Contracts
- Invoicing
- Payments
- Scheduling
- Creative Entrepreneurs
- Small Business
---
