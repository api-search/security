---
api_specs:
- filename: fyno-fire-an-event-api-openapi.yml
  format: yaml
  label: Fyno Fire an Event API
  slug: fyno-fire-an-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyno/openapi/fyno-fire-an-event-api-openapi.yml
- filename: fyno-fyno-verify-api-openapi.yml
  format: yaml
  label: Fyno Verify API
  slug: fyno-fyno-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyno/openapi/fyno-fyno-verify-api-openapi.yml
- filename: fyno-manage-user-profiles-api-openapi.yml
  format: yaml
  label: Fyno Manage User Profiles API
  slug: fyno-manage-user-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyno/openapi/fyno-manage-user-profiles-api-openapi.yml
- filename: fyno-manage-user-subscriptions-preferences-api-openapi.yml
  format: yaml
  label: Fyno Manage User Subscriptions & Preferences API
  slug: fyno-manage-user-subscriptions-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyno/openapi/fyno-manage-user-subscriptions-preferences-api-openapi.yml
- filename: fyno-suppression-list-api-openapi.yml
  format: yaml
  label: Fyno Suppression List API
  slug: fyno-suppression-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyno/openapi/fyno-suppression-list-api-openapi.yml
- filename: fyno-user-properties-api-openapi.yml
  format: yaml
  label: Fyno User Properties API
  slug: fyno-user-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyno/openapi/fyno-user-properties-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: fyno.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
hosts:
- cert_expires: May 10 23:59:59 2027 GMT
  host: fyno.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: api.fyno.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fyno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fyno, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Fyno
provider_slug: fyno
slug: fyno-domain-security
source_filename: fyno-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fyno.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fyno.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fyno.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fyno/security/fyno-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Notification
- Messaging
- Communications
- Push Notifications
- Email
- SMS
- WhatsApp
- In-App
- Orchestration
- Multi-Channel
---
