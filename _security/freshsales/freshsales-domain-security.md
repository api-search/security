---
api_specs:
- filename: freshsales-appointments-api-openapi.yml
  format: yaml
  label: Freshsales Appointments API
  slug: freshsales-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-appointments-api-openapi.yml
- filename: freshsales-calls-api-openapi.yml
  format: yaml
  label: Freshsales Calls API
  slug: freshsales-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-calls-api-openapi.yml
- filename: freshsales-contacts-api-openapi.yml
  format: yaml
  label: Freshsales Contacts API
  slug: freshsales-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-contacts-api-openapi.yml
- filename: freshsales-deals-api-openapi.yml
  format: yaml
  label: Freshsales Deals API
  slug: freshsales-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-deals-api-openapi.yml
- filename: freshsales-jobs-api-openapi.yml
  format: yaml
  label: Freshsales Jobs API
  slug: freshsales-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-jobs-api-openapi.yml
- filename: freshsales-lists-api-openapi.yml
  format: yaml
  label: Freshsales Lists API
  slug: freshsales-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-lists-api-openapi.yml
- filename: freshsales-notes-api-openapi.yml
  format: yaml
  label: Freshsales Notes API
  slug: freshsales-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-notes-api-openapi.yml
- filename: freshsales-products-api-openapi.yml
  format: yaml
  label: Freshsales Products API
  slug: freshsales-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-products-api-openapi.yml
- filename: freshsales-search-api-openapi.yml
  format: yaml
  label: Freshsales Search API
  slug: freshsales-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-search-api-openapi.yml
- filename: freshsales-tasks-api-openapi.yml
  format: yaml
  label: Freshsales Tasks API
  slug: freshsales-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-tasks-api-openapi.yml
- filename: freshsales-sales-accounts-api-openapi.yml
  format: yaml
  label: Freshsales Sales Accounts API
  slug: freshsales-sales-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-sales-accounts-api-openapi.yml
- filename: freshsales-sales-activities-api-openapi.yml
  format: yaml
  label: Freshsales Sales Activities API
  slug: freshsales-sales-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshsales/openapi/freshsales-sales-activities-api-openapi.yml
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
  domain: freshworks.com
  mta_sts: true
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
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
  - twilio
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: myfreshworks.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 08:48:43 2027 GMT
  host: www.freshworks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: developers.freshworks.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: <bundle-alias>.myfreshworks.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Freshsales Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freshsales, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Freshsales
provider_slug: freshsales
slug: freshsales-domain-security
source_filename: freshsales-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.freshworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:48:43 2027 GMT\n  hsts: null\n- host: developers.freshworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: <bundle-alias>.myfreshworks.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: freshworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: myfreshworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freshsales/security/freshsales-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Sales
- Contacts
- Deals
- Pipelines
- Lead Management
- Freshworks
---
