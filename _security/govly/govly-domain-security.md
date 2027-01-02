---
api_specs:
- filename: govly-awards-api-openapi.yml
  format: yaml
  label: Govly Awards API
  slug: govly-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-awards-api-openapi.yml
- filename: govly-documents-api-openapi.yml
  format: yaml
  label: Govly Documents API
  slug: govly-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-documents-api-openapi.yml
- filename: govly-follows-api-openapi.yml
  format: yaml
  label: Govly Follows API
  slug: govly-follows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-follows-api-openapi.yml
- filename: govly-inbox-api-openapi.yml
  format: yaml
  label: Govly Inbox API
  slug: govly-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-inbox-api-openapi.yml
- filename: govly-opportunities-api-openapi.yml
  format: yaml
  label: Govly Opportunities API
  slug: govly-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-opportunities-api-openapi.yml
- filename: govly-quote-submissions-api-openapi.yml
  format: yaml
  label: Govly Quote Submissions API
  slug: govly-quote-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-quote-submissions-api-openapi.yml
- filename: govly-saved-searches-api-openapi.yml
  format: yaml
  label: Govly Saved Searches API
  slug: govly-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-saved-searches-api-openapi.yml
- filename: govly-workspace-attachments-api-openapi.yml
  format: yaml
  label: Govly Workspace Attachments API
  slug: govly-workspace-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspace-attachments-api-openapi.yml
- filename: govly-workspace-comments-api-openapi.yml
  format: yaml
  label: Govly Workspace Comments API
  slug: govly-workspace-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspace-comments-api-openapi.yml
- filename: govly-workspace-members-api-openapi.yml
  format: yaml
  label: Govly Workspace Members API
  slug: govly-workspace-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspace-members-api-openapi.yml
- filename: govly-workspaces-api-openapi.yml
  format: yaml
  label: Govly Workspaces API
  slug: govly-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspaces-api-openapi.yml
- filename: govly-contacts-api-openapi.yml
  format: yaml
  label: Govly Contacts API
  slug: govly-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-contacts-api-openapi.yml
- filename: govly-organization-labels-api-openapi.yml
  format: yaml
  label: Govly Organization Labels API
  slug: govly-organization-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-organization-labels-api-openapi.yml
- filename: govly-organization-users-api-openapi.yml
  format: yaml
  label: Govly Organization Users API
  slug: govly-organization-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-organization-users-api-openapi.yml
- filename: govly-places-api-openapi.yml
  format: yaml
  label: Govly Places API
  slug: govly-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-places-api-openapi.yml
- filename: govly-product-catalogs-api-openapi.yml
  format: yaml
  label: Govly Product Catalogs API
  slug: govly-product-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-product-catalogs-api-openapi.yml
- filename: govly-shares-api-openapi.yml
  format: yaml
  label: Govly Shares API
  slug: govly-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-shares-api-openapi.yml
- filename: govly-signals-api-openapi.yml
  format: yaml
  label: Govly Signals API
  slug: govly-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-signals-api-openapi.yml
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
  domain: govly.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - slack
hosts:
- cert_expires: Feb  9 22:41:49 2027 GMT
  host: www.govly.com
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
- cert_expires: Mar  4 13:08:19 2027 GMT
  host: docs.govly.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 05:49:27 2027 GMT
  host: app.govly.com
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
name: Govly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Govly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Govly
provider_slug: govly
slug: govly-domain-security
source_filename: govly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.govly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:41:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.govly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 13:08:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.govly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 05:49:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: govly.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/govly/security/govly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- Public Sector
- Procurement
- Government Contracting
- GovTech
- Market Intelligence
- Awards
- Opportunities
- Agents
---
