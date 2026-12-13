---
api_specs:
- filename: pubnub-asyncapi.yml
  format: yaml
  label: PubNub REST API
  slug: rest-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/pubnub/asyncapi/pubnub-asyncapi.yml
- filename: pubnub-admin-openapi-generated.yml
  format: yaml
  label: PubNub Admin API
  slug: admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubnub/openapi/_ae-authored/pubnub-admin-openapi-generated.yml
- filename: pubnub-analytics-openapi-generated.yml
  format: yaml
  label: PubNub analytics API
  slug: analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubnub/openapi/_ae-authored/pubnub-analytics-openapi-generated.yml
- filename: pubnub-core-openapi-generated.yml
  format: yaml
  label: PubNub core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubnub/openapi/_ae-authored/pubnub-core-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: pubnub.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: pndsn.com
  spf: true
hosts:
- cert_expires: Jun 12 18:06:13 2027 GMT
  host: www.pubnub.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
- cert_expires: Dec 25 23:11:54 2026 GMT
  host: ps.pndsn.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: admin.pubnub.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PubNub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PubNub, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PubNub
provider_slug: pubnub
slug: pubnub-domain-security
source_filename: pubnub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pubnub.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 18:06:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: ps.pndsn.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 23:11:54 2026 GMT\n  hsts: null\n- host: admin.pubnub.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pubnub.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: pndsn.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pubnub/security/pubnub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real-Time
- WebSocket
- Pub/Sub
- IoT
- Messaging
- Chat
- Presence
- Functions
---
