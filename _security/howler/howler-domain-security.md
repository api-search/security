---
api_specs:
- filename: howler-artists-api-openapi.yml
  format: yaml
  label: Howler Artists API
  slug: howler-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-artists-api-openapi.yml
- filename: howler-assign-ticket-api-openapi.yml
  format: yaml
  label: Howler Assign Ticket API
  slug: howler-assign-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-assign-ticket-api-openapi.yml
- filename: howler-bank-account-api-openapi.yml
  format: yaml
  label: Howler Bank Account API
  slug: howler-bank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-bank-account-api-openapi.yml
- filename: howler-basic-authentication-api-openapi.yml
  format: yaml
  label: Howler Basic Authentication API
  slug: howler-basic-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-basic-authentication-api-openapi.yml
- filename: howler-cashless-tags-api-openapi.yml
  format: yaml
  label: Howler Cashless Tags API
  slug: howler-cashless-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-cashless-tags-api-openapi.yml
- filename: howler-cashout-api-openapi.yml
  format: yaml
  label: Howler Cashout API
  slug: howler-cashout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-cashout-api-openapi.yml
- filename: howler-email-otp-api-openapi.yml
  format: yaml
  label: Howler Email OTP API
  slug: howler-email-otp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-email-otp-api-openapi.yml
- filename: howler-events-api-openapi.yml
  format: yaml
  label: Howler Events API
  slug: howler-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-events-api-openapi.yml
- filename: howler-third-party-oauth-api-openapi.yml
  format: yaml
  label: Howler Third Party OAuth API
  slug: howler-third-party-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-third-party-oauth-api-openapi.yml
- filename: howler-tickets-api-openapi.yml
  format: yaml
  label: Howler Tickets API
  slug: howler-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-tickets-api-openapi.yml
- filename: howler-top-up-api-openapi.yml
  format: yaml
  label: Howler Top Up API
  slug: howler-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-top-up-api-openapi.yml
- filename: howler-top-up-cashless-tag-api-openapi.yml
  format: yaml
  label: Howler Top Up Cashless Tag API
  slug: howler-top-up-cashless-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-top-up-cashless-tag-api-openapi.yml
- filename: howler-top-up-ticket-api-openapi.yml
  format: yaml
  label: Howler Top Up Ticket API
  slug: howler-top-up-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-top-up-ticket-api-openapi.yml
- filename: howler-topupables-api-openapi.yml
  format: yaml
  label: Howler Topupables API
  slug: howler-topupables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-topupables-api-openapi.yml
- filename: howler-transfer-ticket-api-openapi.yml
  format: yaml
  label: Howler Transfer Ticket API
  slug: howler-transfer-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-transfer-ticket-api-openapi.yml
- filename: howler-user-api-openapi.yml
  format: yaml
  label: Howler User API
  slug: howler-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-user-api-openapi.yml
- filename: howler-oauth-api-openapi.yml
  format: yaml
  label: Howler O Auth API
  slug: howler-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howler/openapi/howler-oauth-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: howler.co.za
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 13 23:59:59 2027 GMT
  host: www.howler.co.za
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 13 23:59:59 2027 GMT
  host: organisers.howler.co.za
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 13 23:59:59 2027 GMT
  host: developer.howler.co.za
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Howler Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Howler, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Howler
provider_slug: howler
slug: howler-domain-security
source_filename: howler-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.howler.co.za\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: organisers.howler.co.za\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.howler.co.za\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: howler.co.za\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/howler/security/howler-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Event
- Ticketing
- Payments
- Cashless
- RFID
- Event Management
- Fintech
- South Africa
---
