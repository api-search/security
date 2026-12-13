---
api_specs:
- filename: pusher-asyncapi.yml
  format: yaml
  label: Pusher Channels API
  slug: channels-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/pusher/asyncapi/pusher-asyncapi.yml
- filename: pusher-channels-api-openapi.yml
  format: yaml
  label: Pusher Channels API
  slug: pusher-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pusher/openapi/pusher-channels-api-openapi.yml
- filename: pusher-events-api-openapi.yml
  format: yaml
  label: Pusher Events API
  slug: pusher-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pusher/openapi/pusher-events-api-openapi.yml
- filename: pusher-users-api-openapi.yml
  format: yaml
  label: Pusher Users API
  slug: pusher-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pusher/openapi/pusher-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: pusher.com
  spf: true
hosts:
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: www.pusher.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: pusher.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pusher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pusher, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pusher
provider_slug: pusher
slug: pusher-domain-security
source_filename: pusher-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pusher.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: pusher.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pusher.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pusher/security/pusher-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real-Time
- WebSocket
- Pub/Sub
- Push Notifications
- Messaging
---
