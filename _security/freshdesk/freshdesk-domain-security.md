---
api_specs:
- filename: freshdesk-webhook-api-asyncapi.yml
  format: yaml
  label: Freshdesk Webhook API
  slug: webhook-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/freshdesk/asyncapi/freshdesk-webhook-api-asyncapi.yml
- filename: freshdesk-agents-api-openapi.yml
  format: yaml
  label: freshdesk Agents API
  slug: freshdesk-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-agents-api-openapi.yml
- filename: freshdesk-business-hours-api-openapi.yml
  format: yaml
  label: freshdesk Business Hours API
  slug: freshdesk-business-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-business-hours-api-openapi.yml
- filename: freshdesk-companies-api-openapi.yml
  format: yaml
  label: freshdesk Companies API
  slug: freshdesk-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-companies-api-openapi.yml
- filename: freshdesk-contacts-api-openapi.yml
  format: yaml
  label: freshdesk Contacts API
  slug: freshdesk-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-contacts-api-openapi.yml
- filename: freshdesk-conversations-api-openapi.yml
  format: yaml
  label: freshdesk Conversations API
  slug: freshdesk-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-conversations-api-openapi.yml
- filename: freshdesk-email-configs-api-openapi.yml
  format: yaml
  label: freshdesk Email Configs API
  slug: freshdesk-email-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-email-configs-api-openapi.yml
- filename: freshdesk-groups-api-openapi.yml
  format: yaml
  label: freshdesk Groups API
  slug: freshdesk-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-groups-api-openapi.yml
- filename: freshdesk-products-api-openapi.yml
  format: yaml
  label: freshdesk Products API
  slug: freshdesk-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-products-api-openapi.yml
- filename: freshdesk-roles-api-openapi.yml
  format: yaml
  label: freshdesk Roles API
  slug: freshdesk-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-roles-api-openapi.yml
- filename: freshdesk-satisfaction-ratings-api-openapi.yml
  format: yaml
  label: freshdesk Satisfaction Ratings API
  slug: freshdesk-satisfaction-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-satisfaction-ratings-api-openapi.yml
- filename: freshdesk-search-api-openapi.yml
  format: yaml
  label: freshdesk Search API
  slug: freshdesk-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-search-api-openapi.yml
- filename: freshdesk-sla-policies-api-openapi.yml
  format: yaml
  label: freshdesk SLA Policies API
  slug: freshdesk-sla-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-sla-policies-api-openapi.yml
- filename: freshdesk-solutions-api-openapi.yml
  format: yaml
  label: freshdesk Solutions API
  slug: freshdesk-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-solutions-api-openapi.yml
- filename: freshdesk-tickets-api-openapi.yml
  format: yaml
  label: freshdesk Tickets API
  slug: freshdesk-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-tickets-api-openapi.yml
- filename: freshdesk-time-entries-api-openapi.yml
  format: yaml
  label: freshdesk Time Entries API
  slug: freshdesk-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshdesk/openapi/freshdesk-time-entries-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "pki.goog"
  - 0 issue "amazontrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freshdesk.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: freshdesk.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 19:27:02 2027 GMT
  host: support.freshdesk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: developers.freshdesk.com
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
name: Freshdesk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freshdesk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Freshdesk
provider_slug: freshdesk
slug: freshdesk-domain-security
source_filename: freshdesk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freshdesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: null\n- host: support.freshdesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 19:27:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.freshdesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: freshdesk.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n\
  \  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freshdesk/security/freshdesk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Customer Service
- Application
- Help Desk
- Ticketing
---
