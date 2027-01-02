---
api_specs:
- filename: pushbullet-asyncapi.yml
  format: yaml
  label: Pushbullet Realtime Event Stream
  slug: realtime-event-stream
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/pushbullet/refs/heads/main/openapi/pushbullet-asyncapi.yml
- filename: pushbullet-channels-api-openapi.yml
  format: yaml
  label: Pushbullet Channels API
  slug: pushbullet-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushbullet/openapi/pushbullet-channels-api-openapi.yml
- filename: pushbullet-chats-api-openapi.yml
  format: yaml
  label: Pushbullet Chats API
  slug: pushbullet-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushbullet/openapi/pushbullet-chats-api-openapi.yml
- filename: pushbullet-devices-api-openapi.yml
  format: yaml
  label: Pushbullet Devices API
  slug: pushbullet-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushbullet/openapi/pushbullet-devices-api-openapi.yml
- filename: pushbullet-ephemerals-api-openapi.yml
  format: yaml
  label: Pushbullet Ephemerals API
  slug: pushbullet-ephemerals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushbullet/openapi/pushbullet-ephemerals-api-openapi.yml
- filename: pushbullet-pushes-api-openapi.yml
  format: yaml
  label: Pushbullet Pushes API
  slug: pushbullet-pushes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushbullet/openapi/pushbullet-pushes-api-openapi.yml
- filename: pushbullet-subscriptions-api-openapi.yml
  format: yaml
  label: Pushbullet Subscriptions API
  slug: pushbullet-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushbullet/openapi/pushbullet-subscriptions-api-openapi.yml
- filename: pushbullet-texts-api-openapi.yml
  format: yaml
  label: Pushbullet Texts API
  slug: pushbullet-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushbullet/openapi/pushbullet-texts-api-openapi.yml
- filename: pushbullet-upload-api-openapi.yml
  format: yaml
  label: Pushbullet Upload API
  slug: pushbullet-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushbullet/openapi/pushbullet-upload-api-openapi.yml
- filename: pushbullet-users-api-openapi.yml
  format: yaml
  label: Pushbullet Users API
  slug: pushbullet-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushbullet/openapi/pushbullet-users-api-openapi.yml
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
  domain: pushbullet.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 05:55:45 2027 GMT
  host: www.pushbullet.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 05:55:45 2027 GMT
  host: docs.pushbullet.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 00:48:36 2027 GMT
  host: api.pushbullet.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pushbullet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pushbullet, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pushbullet
provider_slug: pushbullet
slug: pushbullet-domain-security
source_filename: pushbullet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pushbullet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 05:55:45 2027 GMT\n  hsts: false\n- host: docs.pushbullet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 05:55:45 2027 GMT\n  hsts: false\n- host: api.pushbullet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:48:36 2027 GMT\n  hsts: null\ndomains:\n- domain: pushbullet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pushbullet/security/pushbullet-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Notification
- Messaging
- Push Notifications
- Device Sync
- SMS
- File Transfer
---
