---
api_specs:
- filename: atvenu-atvenu-api-api-openapi.yml
  format: yaml
  label: atVenu AtVenu API
  slug: atvenu-atvenu-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-atvenu-api-api-openapi.yml
- filename: atvenu-download-api-openapi.yml
  format: yaml
  label: atVenu Download API
  slug: atvenu-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-download-api-openapi.yml
- filename: atvenu-downloads-api-openapi.yml
  format: yaml
  label: atVenu Downloads API
  slug: atvenu-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-downloads-api-openapi.yml
- filename: atvenu-help-center-api-openapi.yml
  format: yaml
  label: atVenu Help Center API
  slug: atvenu-help-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-help-center-api-openapi.yml
- filename: atvenu-incidents-api-openapi.yml
  format: yaml
  label: atVenu Incidents API
  slug: atvenu-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-incidents-api-openapi.yml
- filename: atvenu-incremental-api-openapi.yml
  format: yaml
  label: atVenu Incremental API
  slug: atvenu-incremental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-incremental-api-openapi.yml
- filename: atvenu-register-api-openapi.yml
  format: yaml
  label: atVenu Register API
  slug: atvenu-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-register-api-openapi.yml
- filename: atvenu-services-api-openapi.yml
  format: yaml
  label: atVenu Services API
  slug: atvenu-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-services-api-openapi.yml
- filename: atvenu-sunshine-api-openapi.yml
  format: yaml
  label: atVenu Sunshine API
  slug: atvenu-sunshine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-sunshine-api-openapi.yml
- filename: atvenu-tickets-api-openapi.yml
  format: yaml
  label: atVenu Tickets API
  slug: atvenu-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-tickets-api-openapi.yml
- filename: atvenu-user-profiles-api-openapi.yml
  format: yaml
  label: atVenu User Profiles API
  slug: atvenu-user-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-user-profiles-api-openapi.yml
- filename: atvenu-users-api-openapi.yml
  format: yaml
  label: atVenu Users API
  slug: atvenu-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-users-api-openapi.yml
- filename: atvenu-webhooks-api-openapi.yml
  format: yaml
  label: atVenu Webhooks API
  slug: atvenu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-webhooks-api-openapi.yml
- filename: atvenu-webstore-api-openapi.yml
  format: yaml
  label: atVenu Webstore API
  slug: atvenu-webstore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-webstore-api-openapi.yml
- filename: atvenu-graph-ql-api-openapi.yml
  format: yaml
  label: atVenu Graph QL API
  slug: atvenu-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-graph-ql-api-openapi.yml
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
  domain: atvenu.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zendesk.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb 10 03:26:23 2027 GMT
  host: www.atvenu.com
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
- cert_expires: Feb 23 17:59:55 2027 GMT
  host: developer.zendesk.com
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
- cert_expires: Mar  7 09:46:47 2027 GMT
  host: support.zendesk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: atVenu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for atVenu, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: atVenu
provider_slug: atvenu
slug: atvenu-domain-security
source_filename: atvenu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.atvenu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 03:26:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.zendesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:59:55 2027 GMT\n  hsts: false\n- host: support.zendesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:46:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: atvenu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - microsoft\n  - stripe\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zendesk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atvenu/security/atvenu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Live Events
- Commerce
- Point-of-Sale
---
