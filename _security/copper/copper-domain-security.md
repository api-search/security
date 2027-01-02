---
api_specs:
- filename: copper-webhooks-api-openapi.yml
  format: yaml
  label: Copper Webhooks API
  slug: copper-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-webhooks-api-openapi.yml
- filename: copper-account-api-openapi.yml
  format: yaml
  label: Copper Account API
  slug: copper-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-account-api-openapi.yml
- filename: copper-custom-fields-api-openapi.yml
  format: yaml
  label: Copper Custom Fields API
  slug: copper-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-custom-fields-api-openapi.yml
- filename: copper-field-layouts-api-openapi.yml
  format: yaml
  label: Copper Field Layouts API
  slug: copper-field-layouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-field-layouts-api-openapi.yml
- filename: copper-related-items-api-openapi.yml
  format: yaml
  label: Copper Related Items API
  slug: copper-related-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-related-items-api-openapi.yml
- filename: copper-tags-api-openapi.yml
  format: yaml
  label: Copper Tags API
  slug: copper-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-tags-api-openapi.yml
- filename: copper-activities-api-openapi.yml
  format: yaml
  label: Copper Activities API
  slug: copper-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-activities-api-openapi.yml
- filename: copper-companies-api-openapi.yml
  format: yaml
  label: Copper Companies API
  slug: copper-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-companies-api-openapi.yml
- filename: copper-leads-api-openapi.yml
  format: yaml
  label: Copper Leads API
  slug: copper-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-leads-api-openapi.yml
- filename: copper-opportunities-api-openapi.yml
  format: yaml
  label: Copper Opportunities API
  slug: copper-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-opportunities-api-openapi.yml
- filename: copper-people-api-openapi.yml
  format: yaml
  label: Copper People API
  slug: copper-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-people-api-openapi.yml
- filename: copper-tasks-api-openapi.yml
  format: yaml
  label: Copper Tasks API
  slug: copper-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copper/openapi/copper-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "rapidssl.com"
  - 0 issue "www.digicert.com"
  - 0 iodef "mailto:ops@copper.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: copper.com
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
  - google
  - microsoft
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb 14 05:52:07 2027 GMT
  host: www.copper.com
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
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: developer.copper.com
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
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: api.copper.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Copper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Copper, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Copper
provider_slug: copper
slug: copper-domain-security
source_filename: copper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.copper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:52:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.copper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: false\n- host: api.copper.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: copper.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"rapidssl.com\"\n  - 0 issue \"www.digicert.com\"\n  - 0 iodef \"mailto:ops@copper.com\"\
  \n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/copper/security/copper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Activities
- Companies
- Contact Relationship Management
- Contacts
- CRM
- Google Workspace
- Leads
- Opportunities
- People
- Project
- Sales
- Task
- Software-as-a-Service
- Marketing
---
