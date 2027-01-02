---
api_specs:
- filename: notificationapi-in-app-inbox-api-openapi.yml
  format: yaml
  label: NotificationAPI In-App Inbox API
  slug: notificationapi-in-app-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notificationapi/openapi/notificationapi-in-app-inbox-api-openapi.yml
- filename: notificationapi-logs-api-openapi.yml
  format: yaml
  label: NotificationAPI Logs API
  slug: notificationapi-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notificationapi/openapi/notificationapi-logs-api-openapi.yml
- filename: notificationapi-notifications-api-openapi.yml
  format: yaml
  label: NotificationAPI Notifications API
  slug: notificationapi-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notificationapi/openapi/notificationapi-notifications-api-openapi.yml
- filename: notificationapi-schedule-api-openapi.yml
  format: yaml
  label: NotificationAPI Schedule API
  slug: notificationapi-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notificationapi/openapi/notificationapi-schedule-api-openapi.yml
- filename: notificationapi-send-api-openapi.yml
  format: yaml
  label: NotificationAPI Send API
  slug: notificationapi-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notificationapi/openapi/notificationapi-send-api-openapi.yml
- filename: notificationapi-user-preferences-api-openapi.yml
  format: yaml
  label: NotificationAPI User Preferences API
  slug: notificationapi-user-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notificationapi/openapi/notificationapi-user-preferences-api-openapi.yml
- filename: notificationapi-users-api-openapi.yml
  format: yaml
  label: NotificationAPI Users API
  slug: notificationapi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notificationapi/openapi/notificationapi-users-api-openapi.yml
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
  domain: notificationapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: www.notificationapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: docs.notificationapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NotificationAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NotificationAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: NotificationAPI
provider_slug: notificationapi
slug: notificationapi-domain-security
source_filename: notificationapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.notificationapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.notificationapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: notificationapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/notificationapi/security/notificationapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Notification
- Messaging
- Email
- SMS
- Push
- In-App Inbox
---
