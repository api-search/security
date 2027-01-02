---
api_specs:
- filename: richpanel-channel-api-openapi.yml
  format: yaml
  label: Richpanel Channel API
  slug: richpanel-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-channel-api-openapi.yml
- filename: richpanel-customers-api-openapi.yml
  format: yaml
  label: Richpanel Customers API
  slug: richpanel-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-customers-api-openapi.yml
- filename: richpanel-file-api-openapi.yml
  format: yaml
  label: Richpanel File API
  slug: richpanel-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-file-api-openapi.yml
- filename: richpanel-order-api-openapi.yml
  format: yaml
  label: Richpanel Order API
  slug: richpanel-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-order-api-openapi.yml
- filename: richpanel-reports-api-openapi.yml
  format: yaml
  label: Richpanel Reports API
  slug: richpanel-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-reports-api-openapi.yml
- filename: richpanel-subscription-api-openapi.yml
  format: yaml
  label: Richpanel Subscription API
  slug: richpanel-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-subscription-api-openapi.yml
- filename: richpanel-tags-api-openapi.yml
  format: yaml
  label: Richpanel Tags API
  slug: richpanel-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-tags-api-openapi.yml
- filename: richpanel-tasks-api-openapi.yml
  format: yaml
  label: Richpanel Tasks API
  slug: richpanel-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-tasks-api-openapi.yml
- filename: richpanel-teams-api-openapi.yml
  format: yaml
  label: Richpanel Teams API
  slug: richpanel-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-teams-api-openapi.yml
- filename: richpanel-tickets-api-openapi.yml
  format: yaml
  label: Richpanel Tickets API
  slug: richpanel-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-tickets-api-openapi.yml
- filename: richpanel-users-api-openapi.yml
  format: yaml
  label: Richpanel Users API
  slug: richpanel-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richpanel/openapi/richpanel-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: richpanel.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Feb  4 11:39:24 2027 GMT
  host: richpanel.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 01:34:01 2027 GMT
  host: api.richpanel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Richpanel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Richpanel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Richpanel
provider_slug: richpanel
slug: richpanel-domain-security
source_filename: richpanel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: richpanel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 11:39:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.richpanel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 01:34:01 2027 GMT\n  hsts: null\ndomains:\n- domain: richpanel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/richpanel/security/richpanel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Help Desk
- AI Support
- E-Commerce
- Automation
---
