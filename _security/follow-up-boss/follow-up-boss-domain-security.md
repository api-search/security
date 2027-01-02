---
api_specs:
- filename: follow-up-boss-calls-api-openapi.yml
  format: yaml
  label: Follow Up Boss Calls API
  slug: follow-up-boss-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/follow-up-boss/openapi/follow-up-boss-calls-api-openapi.yml
- filename: follow-up-boss-deals-api-openapi.yml
  format: yaml
  label: Follow Up Boss Deals API
  slug: follow-up-boss-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/follow-up-boss/openapi/follow-up-boss-deals-api-openapi.yml
- filename: follow-up-boss-events-api-openapi.yml
  format: yaml
  label: Follow Up Boss Events API
  slug: follow-up-boss-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/follow-up-boss/openapi/follow-up-boss-events-api-openapi.yml
- filename: follow-up-boss-notes-api-openapi.yml
  format: yaml
  label: Follow Up Boss Notes API
  slug: follow-up-boss-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/follow-up-boss/openapi/follow-up-boss-notes-api-openapi.yml
- filename: follow-up-boss-people-api-openapi.yml
  format: yaml
  label: Follow Up Boss People API
  slug: follow-up-boss-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/follow-up-boss/openapi/follow-up-boss-people-api-openapi.yml
- filename: follow-up-boss-tasks-api-openapi.yml
  format: yaml
  label: Follow Up Boss Tasks API
  slug: follow-up-boss-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/follow-up-boss/openapi/follow-up-boss-tasks-api-openapi.yml
- filename: follow-up-boss-textmessages-api-openapi.yml
  format: yaml
  label: Follow Up Boss TextMessages API
  slug: follow-up-boss-textmessages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/follow-up-boss/openapi/follow-up-boss-textmessages-api-openapi.yml
- filename: follow-up-boss-webhooks-api-openapi.yml
  format: yaml
  label: Follow Up Boss Webhooks API
  slug: follow-up-boss-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/follow-up-boss/openapi/follow-up-boss-webhooks-api-openapi.yml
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
  domain: followupboss.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Jan 25 00:00:59 2027 GMT
  host: www.followupboss.com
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
- cert_expires: Feb  9 11:05:15 2027 GMT
  host: docs.followupboss.com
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
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: api.followupboss.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Follow Up Boss Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Follow Up Boss, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Follow Up Boss
provider_slug: follow-up-boss
slug: follow-up-boss-domain-security
source_filename: follow-up-boss-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.followupboss.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 00:00:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.followupboss.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:05:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.followupboss.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: followupboss.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n\
  \  - microsoft\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/follow-up-boss/security/follow-up-boss-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- CRM
- Lead Management
- Sales Automation
- Follow Up
- Pipeline Management
---
