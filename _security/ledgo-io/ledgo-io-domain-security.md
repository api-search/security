---
api_specs:
- filename: ledgo-io-companies-api-openapi.yml
  format: yaml
  label: Ledgo CRM Companies API
  slug: ledgo-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgo-io/openapi/ledgo-io-companies-api-openapi.yml
- filename: ledgo-io-contacts-api-openapi.yml
  format: yaml
  label: Ledgo CRM Contacts API
  slug: ledgo-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgo-io/openapi/ledgo-io-contacts-api-openapi.yml
- filename: ledgo-io-conversations-api-openapi.yml
  format: yaml
  label: Ledgo CRM Conversations API
  slug: ledgo-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgo-io/openapi/ledgo-io-conversations-api-openapi.yml
- filename: ledgo-io-deals-api-openapi.yml
  format: yaml
  label: Ledgo CRM Deals API
  slug: ledgo-io-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgo-io/openapi/ledgo-io-deals-api-openapi.yml
- filename: ledgo-io-leads-api-openapi.yml
  format: yaml
  label: Ledgo CRM Leads API
  slug: ledgo-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgo-io/openapi/ledgo-io-leads-api-openapi.yml
- filename: ledgo-io-quotes-and-invoices-api-openapi.yml
  format: yaml
  label: Ledgo CRM Quotes and invoices API
  slug: ledgo-io-quotes-and-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgo-io/openapi/ledgo-io-quotes-and-invoices-api-openapi.yml
- filename: ledgo-io-tasks-api-openapi.yml
  format: yaml
  label: Ledgo CRM Tasks API
  slug: ledgo-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgo-io/openapi/ledgo-io-tasks-api-openapi.yml
- filename: ledgo-io-workspace-api-openapi.yml
  format: yaml
  label: Ledgo CRM Workspace API
  slug: ledgo-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgo-io/openapi/ledgo-io-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ledgo.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 16 22:17:11 2027 GMT
  host: ledgo.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ledgo CRM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ledgo CRM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ledgo CRM
provider_slug: ledgo-io
slug: ledgo-io-domain-security
source_filename: ledgo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ledgo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 22:17:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ledgo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ledgo-io/security/ledgo-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Artificial Intelligence
- Messaging
- Sales
- Automation
- Software-as-a-Service
---
