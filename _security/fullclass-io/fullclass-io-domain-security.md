---
api_specs:
- filename: fullclass-io-bookings-api-openapi.yml
  format: yaml
  label: FullClass Bookings API
  slug: fullclass-io-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-bookings-api-openapi.yml
- filename: fullclass-io-configuration-api-openapi.yml
  format: yaml
  label: FullClass Configuration API
  slug: fullclass-io-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-configuration-api-openapi.yml
- filename: fullclass-io-courses-api-openapi.yml
  format: yaml
  label: FullClass Courses API
  slug: fullclass-io-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-courses-api-openapi.yml
- filename: fullclass-io-customers-api-openapi.yml
  format: yaml
  label: FullClass Customers API
  slug: fullclass-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-customers-api-openapi.yml
- filename: fullclass-io-diagnostics-api-openapi.yml
  format: yaml
  label: FullClass Diagnostics API
  slug: fullclass-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-diagnostics-api-openapi.yml
- filename: fullclass-io-events-api-openapi.yml
  format: yaml
  label: FullClass Events API
  slug: fullclass-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-events-api-openapi.yml
- filename: fullclass-io-gift-cards-api-openapi.yml
  format: yaml
  label: FullClass Gift Cards API
  slug: fullclass-io-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-gift-cards-api-openapi.yml
- filename: fullclass-io-memberships-api-openapi.yml
  format: yaml
  label: FullClass Memberships API
  slug: fullclass-io-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-memberships-api-openapi.yml
- filename: fullclass-io-promo-codes-api-openapi.yml
  format: yaml
  label: FullClass Promo Codes API
  slug: fullclass-io-promo-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-promo-codes-api-openapi.yml
- filename: fullclass-io-referrals-api-openapi.yml
  format: yaml
  label: FullClass Referrals API
  slug: fullclass-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-referrals-api-openapi.yml
- filename: fullclass-io-waitlists-api-openapi.yml
  format: yaml
  label: FullClass Waitlists API
  slug: fullclass-io-waitlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-waitlists-api-openapi.yml
- filename: fullclass-io-webhooks-api-openapi.yml
  format: yaml
  label: FullClass Webhooks API
  slug: fullclass-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fullclass.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 06:05:53 2027 GMT
  host: fullclass.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FullClass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FullClass, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: FullClass
provider_slug: fullclass-io
slug: fullclass-io-domain-security
source_filename: fullclass-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fullclass.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:05:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fullclass.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fullclass-io/security/fullclass-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Booking
- Scheduling
- Classes
- Studio
- Event
- Payments
- Gift Cards
- Membership
- MCP
- Webhook
---
