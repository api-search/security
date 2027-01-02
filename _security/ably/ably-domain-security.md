---
api_specs:
- filename: ably-apps-api-openapi.yml
  format: yaml
  label: Ably Apps API
  slug: ably-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-apps-api-openapi.yml
- filename: ably-authentication-api-openapi.yml
  format: yaml
  label: Ably Authentication API
  slug: ably-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-authentication-api-openapi.yml
- filename: ably-history-api-openapi.yml
  format: yaml
  label: Ably History API
  slug: ably-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-history-api-openapi.yml
- filename: ably-keys-api-openapi.yml
  format: yaml
  label: Ably Keys API
  slug: ably-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-keys-api-openapi.yml
- filename: ably-namespaces-api-openapi.yml
  format: yaml
  label: Ably Namespaces API
  slug: ably-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-namespaces-api-openapi.yml
- filename: ably-publishing-api-openapi.yml
  format: yaml
  label: Ably Publishing API
  slug: ably-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-publishing-api-openapi.yml
- filename: ably-push-api-openapi.yml
  format: yaml
  label: Ably Push API
  slug: ably-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-push-api-openapi.yml
- filename: ably-queues-api-openapi.yml
  format: yaml
  label: Ably Queues API
  slug: ably-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-queues-api-openapi.yml
- filename: ably-rules-api-openapi.yml
  format: yaml
  label: Ably Rules API
  slug: ably-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-rules-api-openapi.yml
- filename: ably-stats-api-openapi.yml
  format: yaml
  label: Ably Stats API
  slug: ably-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-stats-api-openapi.yml
- filename: ably-status-api-openapi.yml
  format: yaml
  label: Ably Status API
  slug: ably-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-status-api-openapi.yml
- filename: ably-tokens-api-openapi.yml
  format: yaml
  label: Ably Tokens API
  slug: ably-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ably/openapi/ably-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ably.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ably.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 03:50:52 2027 GMT
  host: www.ably.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 03:50:52 2027 GMT
  host: ably.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 23:59:59 2027 GMT
  host: control.ably.net
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ably Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ably, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ably
provider_slug: ably
slug: ably-domain-security
source_filename: ably-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ably.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:50:52 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: ably.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:50:52 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: control.ably.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ably.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue\
  \ \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ably.net\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ably/security/ably-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Real-Time
- WebSocket
- Pub/Sub
- Messaging
- Streaming
- Push Notifications
- Chat
- Live Sync
---
