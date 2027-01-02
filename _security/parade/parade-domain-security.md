---
api_specs:
- filename: parade-available-trucks-api-openapi.yml
  format: yaml
  label: Parade Available Trucks API
  slug: parade-available-trucks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parade/openapi/parade-available-trucks-api-openapi.yml
- filename: parade-bookings-api-openapi.yml
  format: yaml
  label: Parade Bookings API
  slug: parade-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parade/openapi/parade-bookings-api-openapi.yml
- filename: parade-carrier-onboarding-status-api-openapi.yml
  format: yaml
  label: Parade Carrier Onboarding Status API
  slug: parade-carrier-onboarding-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parade/openapi/parade-carrier-onboarding-status-api-openapi.yml
- filename: parade-carrier-synchronization-api-openapi.yml
  format: yaml
  label: Parade Carrier Synchronization API
  slug: parade-carrier-synchronization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parade/openapi/parade-carrier-synchronization-api-openapi.yml
- filename: parade-digital-conversion-api-openapi.yml
  format: yaml
  label: Parade Digital Conversion API
  slug: parade-digital-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parade/openapi/parade-digital-conversion-api-openapi.yml
- filename: parade-load-synchronization-api-openapi.yml
  format: yaml
  label: Parade Load Synchronization API
  slug: parade-load-synchronization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parade/openapi/parade-load-synchronization-api-openapi.yml
- filename: parade-quotes-api-openapi.yml
  format: yaml
  label: Parade Quotes API
  slug: parade-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parade/openapi/parade-quotes-api-openapi.yml
- filename: parade-search-api-openapi.yml
  format: yaml
  label: Parade Search API
  slug: parade-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parade/openapi/parade-search-api-openapi.yml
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
  domain: parade.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Jan 29 15:07:06 2027 GMT
  host: parade.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 12:23:51 2027 GMT
  host: docs.syndication.parade.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 14:08:47 2027 GMT
  host: api.capacity.parade.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Parade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parade, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Parade
provider_slug: parade
slug: parade-domain-security
source_filename: parade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parade.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 15:07:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.syndication.parade.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 12:23:51 2027 GMT\n  hsts: false\n- host: api.capacity.parade.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:08:47 2027 GMT\n  hsts: false\ndomains:\n- domain: parade.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/parade/security/parade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Freight
- Logistics
- Trucking
- Supply Chain
- Capacity Management
- Freight Brokerage
- Transportation
- Load Board
- Artificial Intelligence
---
