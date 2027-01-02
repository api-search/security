---
api_specs:
- filename: onesignal-apps-api-openapi.yml
  format: yaml
  label: OneSignal Apps API
  slug: onesignal-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onesignal/openapi/onesignal-apps-api-openapi.yml
- filename: onesignal-notifications-api-openapi.yml
  format: yaml
  label: OneSignal Notifications API
  slug: onesignal-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onesignal/openapi/onesignal-notifications-api-openapi.yml
- filename: onesignal-players-api-openapi.yml
  format: yaml
  label: OneSignal Players API
  slug: onesignal-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onesignal/openapi/onesignal-players-api-openapi.yml
- filename: onesignal-templates-api-openapi.yml
  format: yaml
  label: OneSignal Templates API
  slug: onesignal-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onesignal/openapi/onesignal-templates-api-openapi.yml
- filename: onesignal-organizations-api-openapi.yml
  format: yaml
  label: OneSignal Organizations API
  slug: onesignal-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onesignal/openapi/onesignal-organizations-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: onesignal.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - miro
hosts:
- cert_expires: Mar  7 20:26:53 2027 GMT
  host: onesignal.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  7 16:54:19 2027 GMT
  host: documentation.onesignal.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  7 17:40:56 2027 GMT
  host: api.onesignal.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OneSignal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OneSignal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: OneSignal
provider_slug: onesignal
slug: onesignal-domain-security
source_filename: onesignal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onesignal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:26:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: documentation.onesignal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:54:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.onesignal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 17:40:56 2027 GMT\n  hsts: null\ndomains:\n- domain: onesignal.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com;\
  \ cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onesignal/security/onesignal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Notification
- Push
- Email
- SMS
- Mobile
- Push Notifications
- Web Push
- Customer Engagement
- Marketing Automation
- Live Activities
- RCS
- In-App Messaging
- Journeys
- Lifecycle Marketing
- MCP
- A2A
---
