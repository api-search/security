---
api_specs:
- filename: urbanfox-cases-api-openapi.yml
  format: yaml
  label: UrbanFox Cases API
  slug: urbanfox-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanfox/openapi/urbanfox-cases-api-openapi.yml
- filename: urbanfox-end-user-accounts-api-openapi.yml
  format: yaml
  label: UrbanFox End User Accounts API
  slug: urbanfox-end-user-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanfox/openapi/urbanfox-end-user-accounts-api-openapi.yml
- filename: urbanfox-metrics-api-openapi.yml
  format: yaml
  label: UrbanFox Metrics API
  slug: urbanfox-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanfox/openapi/urbanfox-metrics-api-openapi.yml
- filename: urbanfox-snippet-api-openapi.yml
  format: yaml
  label: UrbanFox Snippet API
  slug: urbanfox-snippet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanfox/openapi/urbanfox-snippet-api-openapi.yml
- filename: urbanfox-tenants-api-openapi.yml
  format: yaml
  label: UrbanFox Tenants API
  slug: urbanfox-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanfox/openapi/urbanfox-tenants-api-openapi.yml
- filename: urbanfox-oauth-api-openapi.yml
  format: yaml
  label: UrbanFox O Auth API
  slug: urbanfox-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbanfox/openapi/urbanfox-oauth-api-openapi.yml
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
  domain: urbanfox.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - openai
hosts:
- cert_expires: Jan 31 01:05:30 2027 GMT
  host: urbanfox.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  1 05:22:04 2027 GMT
  host: docs.urbanfox.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.demo-retail.urbanfox.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UrbanFox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UrbanFox, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: UrbanFox
provider_slug: urbanfox
slug: urbanfox-domain-security
source_filename: urbanfox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: urbanfox.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:05:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.urbanfox.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 05:22:04 2027 GMT\n  hsts: false\n- host: api.demo-retail.urbanfox.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: urbanfox.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urbanfox/security/urbanfox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fraud Prevention
- Payment Fraud
- Account Takeover
- Bot Detection
- Risk Management
- Security
- Artificial Intelligence
- E-Commerce
---
