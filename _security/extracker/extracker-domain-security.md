---
api_specs:
- filename: extracker-attachments-api-openapi.yml
  format: yaml
  label: Clearstory Attachments API
  slug: extracker-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-attachments-api-openapi.yml
- filename: extracker-change-notifications-api-openapi.yml
  format: yaml
  label: Clearstory Change Notifications API
  slug: extracker-change-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-change-notifications-api-openapi.yml
- filename: extracker-change-order-requests-api-openapi.yml
  format: yaml
  label: Clearstory Change Order Requests API
  slug: extracker-change-order-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-change-order-requests-api-openapi.yml
- filename: extracker-companies-api-openapi.yml
  format: yaml
  label: Clearstory Companies API
  slug: extracker-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-companies-api-openapi.yml
- filename: extracker-contracts-api-openapi.yml
  format: yaml
  label: Clearstory Contracts API
  slug: extracker-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-contracts-api-openapi.yml
- filename: extracker-customers-api-openapi.yml
  format: yaml
  label: Clearstory Customers API
  slug: extracker-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-customers-api-openapi.yml
- filename: extracker-labels-api-openapi.yml
  format: yaml
  label: Clearstory Labels API
  slug: extracker-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-labels-api-openapi.yml
- filename: extracker-lmeo-rates-api-openapi.yml
  format: yaml
  label: Clearstory LMEO Rates API
  slug: extracker-lmeo-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-lmeo-rates-api-openapi.yml
- filename: extracker-projects-api-openapi.yml
  format: yaml
  label: Clearstory Projects API
  slug: extracker-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-projects-api-openapi.yml
- filename: extracker-reason-categories-api-openapi.yml
  format: yaml
  label: Clearstory Reason Categories API
  slug: extracker-reason-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-reason-categories-api-openapi.yml
- filename: extracker-t-m-tags-api-openapi.yml
  format: yaml
  label: Clearstory T&M Tags API
  slug: extracker-t-m-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracker/openapi/extracker-t-m-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: clearstory.build
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  3 12:25:27 2027 GMT
  host: www.clearstory.build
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
- cert_expires: Jan 28 02:58:09 2027 GMT
  host: developer.clearstory.build
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:26:23 2027 GMT
  host: web-api.clearstory.build
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Clearstory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clearstory, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Clearstory
provider_slug: extracker
slug: extracker-domain-security
source_filename: extracker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clearstory.build\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:25:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.clearstory.build\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:58:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: web-api.clearstory.build\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:26:23 2027 GMT\n  hsts: null\ndomains:\n- domain: clearstory.build\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/extracker/security/extracker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Construction
- Change Management
- Software
- Artificial Intelligence
- Project Management
---
