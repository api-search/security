---
api_specs:
- filename: switchfly-machine-to-machine-oauth2-refund-api-openapi.yml
  format: yaml
  label: Switchfly Machine to Machine (OAuth2 & Refund) API
  slug: switchfly-machine-to-machine-oauth2-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchfly/openapi/switchfly-machine-to-machine-oauth2-refund-api-openapi.yml
- filename: switchfly-oauth-2-sso-authorize-api-openapi.yml
  format: yaml
  label: Switchfly OAuth 2 - SSO Authorize API
  slug: switchfly-oauth-2-sso-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchfly/openapi/switchfly-oauth-2-sso-authorize-api-openapi.yml
- filename: switchfly-shopping-flow-api-openapi.yml
  format: yaml
  label: Switchfly Shopping Flow API
  slug: switchfly-shopping-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchfly/openapi/switchfly-shopping-flow-api-openapi.yml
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
  domain: switchfly.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Feb 14 16:21:56 2027 GMT
  host: www.switchfly.com
  hsts: true
  hsts_max_age: 3628800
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Switchfly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Switchfly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Switchfly
provider_slug: switchfly
slug: switchfly-domain-security
source_filename: switchfly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.switchfly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:21:56 2027 GMT\n  hsts: true\n  hsts_max_age: 3628800\ndomains:\n- domain: switchfly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/switchfly/security/switchfly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- Loyalty
- Travel Technology
- Rewards
- Booking
- Dynamic Packaging
- White Label
- Points Redemption
- Travel Commerce
- Loyalty & Incentives
---
