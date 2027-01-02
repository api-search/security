---
api_specs:
- filename: autarc-account-api-openapi.yml
  format: yaml
  label: autarc Account API
  slug: autarc-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-account-api-openapi.yml
- filename: autarc-customer-portal-api-openapi.yml
  format: yaml
  label: autarc Customer Portal API
  slug: autarc-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-customer-portal-api-openapi.yml
- filename: autarc-customers-api-openapi.yml
  format: yaml
  label: autarc Customers API
  slug: autarc-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-customers-api-openapi.yml
- filename: autarc-enquiries-api-openapi.yml
  format: yaml
  label: autarc Enquiries API
  slug: autarc-enquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-enquiries-api-openapi.yml
- filename: autarc-files-api-openapi.yml
  format: yaml
  label: autarc Files API
  slug: autarc-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-files-api-openapi.yml
- filename: autarc-jobs-api-openapi.yml
  format: yaml
  label: autarc Jobs API
  slug: autarc-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-jobs-api-openapi.yml
- filename: autarc-offer-api-openapi.yml
  format: yaml
  label: autarc Offer API
  slug: autarc-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-offer-api-openapi.yml
- filename: autarc-products-api-openapi.yml
  format: yaml
  label: autarc Products API
  slug: autarc-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-products-api-openapi.yml
- filename: autarc-project-stages-api-openapi.yml
  format: yaml
  label: autarc Project Stages API
  slug: autarc-project-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-project-stages-api-openapi.yml
- filename: autarc-projects-api-openapi.yml
  format: yaml
  label: autarc Projects API
  slug: autarc-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-projects-api-openapi.yml
- filename: autarc-pv-plannings-api-openapi.yml
  format: yaml
  label: autarc PV plannings API
  slug: autarc-pv-plannings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-pv-plannings-api-openapi.yml
- filename: autarc-radiators-api-openapi.yml
  format: yaml
  label: autarc Radiators API
  slug: autarc-radiators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-radiators-api-openapi.yml
- filename: autarc-rooms-api-openapi.yml
  format: yaml
  label: autarc Rooms API
  slug: autarc-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-rooms-api-openapi.yml
- filename: autarc-subsidy-applications-api-openapi.yml
  format: yaml
  label: autarc Subsidy Applications API
  slug: autarc-subsidy-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-subsidy-applications-api-openapi.yml
- filename: autarc-tasks-api-openapi.yml
  format: yaml
  label: autarc Tasks API
  slug: autarc-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-tasks-api-openapi.yml
- filename: autarc-team-members-api-openapi.yml
  format: yaml
  label: autarc Team Members API
  slug: autarc-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-team-members-api-openapi.yml
- filename: autarc-teams-api-openapi.yml
  format: yaml
  label: autarc Teams API
  slug: autarc-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-teams-api-openapi.yml
- filename: autarc-time-entries-api-openapi.yml
  format: yaml
  label: autarc Time entries API
  slug: autarc-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-time-entries-api-openapi.yml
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
  domain: autarc.energy
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - openai
  - stripe
hosts:
- cert_expires: Feb 17 08:11:02 2027 GMT
  host: www.autarc.energy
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
- cert_expires: Feb 13 14:06:04 2027 GMT
  host: docs.autarc.energy
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 11:52:06 2027 GMT
  host: api3.autarc.energy
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: autarc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for autarc, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: autarc
provider_slug: autarc
slug: autarc-domain-security
source_filename: autarc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.autarc.energy\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:11:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.autarc.energy\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 14:06:04 2027 GMT\n  hsts: false\n- host: api3.autarc.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:52:06 2027 GMT\n  hsts: null\ndomains:\n- domain: autarc.energy\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - openai\n  - stripe\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autarc/security/autarc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Energy
- Heat Pumps
- Solar
- Construction
- CRM
- Field Service Management
- Webhook
---
