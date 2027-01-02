---
api_specs:
- filename: joblogic-assets-api-openapi.yml
  format: yaml
  label: Joblogic Assets API
  slug: joblogic-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joblogic/openapi/joblogic-assets-api-openapi.yml
- filename: joblogic-contacts-api-openapi.yml
  format: yaml
  label: Joblogic Contacts API
  slug: joblogic-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joblogic/openapi/joblogic-contacts-api-openapi.yml
- filename: joblogic-customers-api-openapi.yml
  format: yaml
  label: Joblogic Customers API
  slug: joblogic-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joblogic/openapi/joblogic-customers-api-openapi.yml
- filename: joblogic-engineers-api-openapi.yml
  format: yaml
  label: Joblogic Engineers API
  slug: joblogic-engineers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joblogic/openapi/joblogic-engineers-api-openapi.yml
- filename: joblogic-invoices-api-openapi.yml
  format: yaml
  label: Joblogic Invoices API
  slug: joblogic-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joblogic/openapi/joblogic-invoices-api-openapi.yml
- filename: joblogic-jobs-api-openapi.yml
  format: yaml
  label: Joblogic Jobs API
  slug: joblogic-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joblogic/openapi/joblogic-jobs-api-openapi.yml
- filename: joblogic-quotes-api-openapi.yml
  format: yaml
  label: Joblogic Quotes API
  slug: joblogic-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joblogic/openapi/joblogic-quotes-api-openapi.yml
- filename: joblogic-sites-api-openapi.yml
  format: yaml
  label: Joblogic Sites API
  slug: joblogic-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joblogic/openapi/joblogic-sites-api-openapi.yml
- filename: joblogic-visits-api-openapi.yml
  format: yaml
  label: Joblogic Visits API
  slug: joblogic-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joblogic/openapi/joblogic-visits-api-openapi.yml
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
  domain: joblogic.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 13 05:02:26 2027 GMT
  host: www.joblogic.com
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
- cert_expires: Jan 25 01:42:06 2027 GMT
  host: apidocs.joblogic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 04:25:00 2027 GMT
  host: api.joblogic.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Joblogic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Joblogic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Joblogic
provider_slug: joblogic
slug: joblogic-domain-security
source_filename: joblogic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.joblogic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:02:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.joblogic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 01:42:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.joblogic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 04:25:00 2027 GMT\n  hsts: null\ndomains:\n- domain: joblogic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - postman\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/joblogic/security/joblogic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Field Service Management
- Job Management
- Scheduling
- Maintenance
- Workforce
- Mobile Workforce
- Trade
- CRM
- Software-as-a-Service
---
