---
api_specs:
- filename: inboxapp-account-links-api-openapi.yml
  format: yaml
  label: Inboxapp Account Links API
  slug: inboxapp-account-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-account-links-api-openapi.yml
- filename: inboxapp-colors-api-openapi.yml
  format: yaml
  label: Inboxapp Colors API
  slug: inboxapp-colors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-colors-api-openapi.yml
- filename: inboxapp-contacts-api-openapi.yml
  format: yaml
  label: Inboxapp Contacts API
  slug: inboxapp-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-contacts-api-openapi.yml
- filename: inboxapp-events-api-openapi.yml
  format: yaml
  label: Inboxapp Events API
  slug: inboxapp-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-events-api-openapi.yml
- filename: inboxapp-members-api-openapi.yml
  format: yaml
  label: Inboxapp Members API
  slug: inboxapp-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-members-api-openapi.yml
- filename: inboxapp-messages-api-openapi.yml
  format: yaml
  label: Inboxapp Messages API
  slug: inboxapp-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-messages-api-openapi.yml
- filename: inboxapp-people-api-openapi.yml
  format: yaml
  label: Inboxapp People API
  slug: inboxapp-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-people-api-openapi.yml
- filename: inboxapp-platforms-api-openapi.yml
  format: yaml
  label: Inboxapp Platforms API
  slug: inboxapp-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-platforms-api-openapi.yml
- filename: inboxapp-relationships-api-openapi.yml
  format: yaml
  label: Inboxapp Relationships API
  slug: inboxapp-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-relationships-api-openapi.yml
- filename: inboxapp-statuses-api-openapi.yml
  format: yaml
  label: Inboxapp Statuses API
  slug: inboxapp-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-statuses-api-openapi.yml
- filename: inboxapp-tags-api-openapi.yml
  format: yaml
  label: Inboxapp Tags API
  slug: inboxapp-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-tags-api-openapi.yml
- filename: inboxapp-team-api-openapi.yml
  format: yaml
  label: Inboxapp Team API
  slug: inboxapp-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-team-api-openapi.yml
- filename: inboxapp-threads-api-openapi.yml
  format: yaml
  label: Inboxapp Threads API
  slug: inboxapp-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-threads-api-openapi.yml
- filename: inboxapp-views-api-openapi.yml
  format: yaml
  label: Inboxapp Views API
  slug: inboxapp-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxapp/openapi/inboxapp-views-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inboxapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 15 21:43:39 2027 GMT
  host: inboxapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 17:22:13 2027 GMT
  host: docs.inboxapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Inboxapp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inboxapp, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Inboxapp
provider_slug: inboxapp
slug: inboxapp-domain-security
source_filename: inboxapp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inboxapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 21:43:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.inboxapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 17:22:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: inboxapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inboxapp/security/inboxapp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CRM
- Messaging
- Sales
- Collaboration
---
