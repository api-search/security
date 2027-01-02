---
api_specs:
- filename: truckstop-booked-rates-api-openapi.yml
  format: yaml
  label: Truckstop Booked Rates API
  slug: truckstop-booked-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-booked-rates-api-openapi.yml
- filename: truckstop-book-it-now-api-openapi.yml
  format: yaml
  label: Truckstop Book It Now API
  slug: truckstop-book-it-now-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-book-it-now-api-openapi.yml
- filename: truckstop-calling-the-authentication-api-api-openapi.yml
  format: yaml
  label: Truckstop Calling the Authentication API
  slug: truckstop-calling-the-authentication-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-calling-the-authentication-api-api-openapi.yml
- filename: truckstop-carrier-hub-api-openapi.yml
  format: yaml
  label: Truckstop Carrier Hub API
  slug: truckstop-carrier-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-carrier-hub-api-openapi.yml
- filename: truckstop-check-a-carrier-s-rmis-certification-status-api-openapi.yml
  format: yaml
  label: Truckstop Check a carrier's RMIS certification status API
  slug: truckstop-check-a-carrier-s-rmis-certification-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-check-a-carrier-s-rmis-certification-status-api-openapi.yml
- filename: truckstop-find-carrier-s-related-to-email-or-phone-api-openapi.yml
  format: yaml
  label: Truckstop Find carrier(s) related to email or phone API
  slug: truckstop-find-carrier-s-related-to-email-or-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-find-carrier-s-related-to-email-or-phone-api-openapi.yml
- filename: truckstop-find-report-by-dot-or-mc-api-openapi.yml
  format: yaml
  label: Truckstop Find report by DOT or MC API
  slug: truckstop-find-report-by-dot-or-mc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-find-report-by-dot-or-mc-api-openapi.yml
- filename: truckstop-manage-your-loads-api-openapi.yml
  format: yaml
  label: Truckstop Manage your loads API
  slug: truckstop-manage-your-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-manage-your-loads-api-openapi.yml
- filename: truckstop-posted-rates-api-openapi.yml
  format: yaml
  label: Truckstop Posted Rates API
  slug: truckstop-posted-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-posted-rates-api-openapi.yml
- filename: truckstop-rate-crowd-sourcing-api-openapi.yml
  format: yaml
  label: Truckstop Rate Crowd Sourcing API
  slug: truckstop-rate-crowd-sourcing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-rate-crowd-sourcing-api-openapi.yml
- filename: truckstop-run-risk-factors-analyses-in-bulk-api-openapi.yml
  format: yaml
  label: Truckstop Run risk factors analyses in bulk API
  slug: truckstop-run-risk-factors-analyses-in-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-run-risk-factors-analyses-in-bulk-api-openapi.yml
- filename: truckstop-user-management-api-openapi.yml
  format: yaml
  label: Truckstop User Management API
  slug: truckstop-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-user-management-api-openapi.yml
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
  domain: truckstop.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Jun 20 18:52:58 2027 GMT
  host: truckstop.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 00:30:06 2027 GMT
  host: developer.truckstop.com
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
- cert_expires: Feb 25 19:38:52 2027 GMT
  host: api.truckstop.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Truckstop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Truckstop, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Truckstop
provider_slug: truckstop
slug: truckstop-domain-security
source_filename: truckstop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: truckstop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 18:52:58 2027 GMT\n  hsts: false\n- host: developer.truckstop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:30:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.truckstop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:38:52 2027 GMT\n  hsts: null\ndomains:\n- domain: truckstop.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n \
  \ dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truckstop/security/truckstop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Freight
- Load Board
- Trucking
- Logistics
- Freight Marketplace
- Carrier Search
- Rate Insights
- Transportation
- Shippers
- Freight Brokerage
---
