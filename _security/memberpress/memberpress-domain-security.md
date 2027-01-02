---
api_specs:
- filename: memberpress-authentication-api-openapi.yml
  format: yaml
  label: MemberPress Authentication API
  slug: memberpress-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-authentication-api-openapi.yml
- filename: memberpress-coupons-api-openapi.yml
  format: yaml
  label: MemberPress Coupons API
  slug: memberpress-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-coupons-api-openapi.yml
- filename: memberpress-events-api-openapi.yml
  format: yaml
  label: MemberPress Events API
  slug: memberpress-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-events-api-openapi.yml
- filename: memberpress-groups-api-openapi.yml
  format: yaml
  label: MemberPress Groups API
  slug: memberpress-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-groups-api-openapi.yml
- filename: memberpress-members-api-openapi.yml
  format: yaml
  label: MemberPress Members API
  slug: memberpress-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-members-api-openapi.yml
- filename: memberpress-memberships-api-openapi.yml
  format: yaml
  label: MemberPress Memberships API
  slug: memberpress-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-memberships-api-openapi.yml
- filename: memberpress-reminders-api-openapi.yml
  format: yaml
  label: MemberPress Reminders API
  slug: memberpress-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-reminders-api-openapi.yml
- filename: memberpress-rules-api-openapi.yml
  format: yaml
  label: MemberPress Rules API
  slug: memberpress-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-rules-api-openapi.yml
- filename: memberpress-subscriptions-api-openapi.yml
  format: yaml
  label: MemberPress Subscriptions API
  slug: memberpress-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-subscriptions-api-openapi.yml
- filename: memberpress-transactions-api-openapi.yml
  format: yaml
  label: MemberPress Transactions API
  slug: memberpress-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-transactions-api-openapi.yml
- filename: memberpress-webhooks-api-openapi.yml
  format: yaml
  label: MemberPress Webhooks API
  slug: memberpress-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memberpress/openapi/memberpress-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: memberpress.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - openai
hosts:
- cert_expires: Jan 29 18:03:36 2027 GMT
  host: memberpress.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MemberPress Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MemberPress, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MemberPress
provider_slug: memberpress
slug: memberpress-domain-security
source_filename: memberpress-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: memberpress.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:03:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: memberpress.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/memberpress/security/memberpress-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Membership
- Subscription
- WordPress
- Payments
- E-Commerce
- Courses
- Content Management
- Webhook
- MCP
---
