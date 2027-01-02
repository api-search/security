---
api_specs:
- filename: rocketreach-account-api-openapi.yml
  format: yaml
  label: RocketReach Account API
  slug: rocketreach-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketreach/openapi/rocketreach-account-api-openapi.yml
- filename: rocketreach-company-data-api-api-openapi.yml
  format: yaml
  label: RocketReach Company Data API
  slug: rocketreach-company-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketreach/openapi/rocketreach-company-data-api-api-openapi.yml
- filename: rocketreach-people-data-api-api-openapi.yml
  format: yaml
  label: RocketReach People Data API
  slug: rocketreach-people-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketreach/openapi/rocketreach-people-data-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rocketreach.co
  mta_sts: true
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Feb  8 19:43:04 2027 GMT
  host: rocketreach.co
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 16:52:15 2027 GMT
  host: docs.rocketreach.co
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
- cert_expires: Feb  8 19:43:04 2027 GMT
  host: api.rocketreach.co
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RocketReach Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RocketReach, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: RocketReach
provider_slug: rocketreach
slug: rocketreach-domain-security
source_filename: rocketreach-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rocketreach.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:43:04 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.rocketreach.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 16:52:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rocketreach.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:43:04 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: rocketreach.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rocketreach/security/rocketreach-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- B2B
- Contact Data
- Email Lookup
- Phone Lookup
- Sales Intelligence
- Lead Generation
- People Search
- Company Search
- Data Enrichment
- Prospecting
- Recruiting
- Webhook
---
