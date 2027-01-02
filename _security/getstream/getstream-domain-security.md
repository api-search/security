---
api_specs:
- filename: getstream-product-common-api-openapi.yml
  format: yaml
  label: Stream Product:common API
  slug: getstream-product-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-product-common-api-openapi.yml
- filename: getstream-product-feeds-api-openapi.yml
  format: yaml
  label: Stream Product:feeds API
  slug: getstream-product-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-product-feeds-api-openapi.yml
- filename: getstream-product-moderation-api-openapi.yml
  format: yaml
  label: Stream Product:moderation API
  slug: getstream-product-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-product-moderation-api-openapi.yml
- filename: getstream-product-video-api-openapi.yml
  format: yaml
  label: Stream Product:video API
  slug: getstream-product-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-product-video-api-openapi.yml
- filename: getstream-application-api-openapi.yml
  format: yaml
  label: Stream Application API
  slug: getstream-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-application-api-openapi.yml
- filename: getstream-campaigns-api-openapi.yml
  format: yaml
  label: Stream Campaigns API
  slug: getstream-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-campaigns-api-openapi.yml
- filename: getstream-channels-api-openapi.yml
  format: yaml
  label: Stream Channels API
  slug: getstream-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-channels-api-openapi.yml
- filename: getstream-devices-api-openapi.yml
  format: yaml
  label: Stream Devices API
  slug: getstream-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-devices-api-openapi.yml
- filename: getstream-members-api-openapi.yml
  format: yaml
  label: Stream Members API
  slug: getstream-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-members-api-openapi.yml
- filename: getstream-messages-api-openapi.yml
  format: yaml
  label: Stream Messages API
  slug: getstream-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-messages-api-openapi.yml
- filename: getstream-moderation-api-openapi.yml
  format: yaml
  label: Stream Moderation API
  slug: getstream-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-moderation-api-openapi.yml
- filename: getstream-permissions-api-openapi.yml
  format: yaml
  label: Stream Permissions API
  slug: getstream-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-permissions-api-openapi.yml
- filename: getstream-reactions-api-openapi.yml
  format: yaml
  label: Stream Reactions API
  slug: getstream-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-reactions-api-openapi.yml
- filename: getstream-roles-api-openapi.yml
  format: yaml
  label: Stream Roles API
  slug: getstream-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-roles-api-openapi.yml
- filename: getstream-threads-api-openapi.yml
  format: yaml
  label: Stream Threads API
  slug: getstream-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-threads-api-openapi.yml
- filename: getstream-users-api-openapi.yml
  format: yaml
  label: Stream Users API
  slug: getstream-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-users-api-openapi.yml
- filename: getstream-product-chat-api-openapi.yml
  format: yaml
  label: Stream Product:chat API
  slug: getstream-product-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getstream/openapi/getstream-product-chat-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getstream.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - miro
  - notion
  - slack
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@getstream.io"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stream-io-api.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 31 13:08:55 2027 GMT
  host: getstream.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: api.stream-io-api.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 12:40:21 2027 GMT
  host: video.stream-io-api.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stream, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Stream
provider_slug: getstream
slug: getstream-domain-security
source_filename: getstream-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getstream.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 13:08:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.stream-io-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: null\n- host: video.stream-io-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 12:40:21 2027 GMT\n  hsts: null\ndomains:\n- domain: getstream.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - miro\n\
  \  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: stream-io-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:security@getstream.io\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getstream/security/getstream-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Chat
- Messaging
- Activity Feeds
- Video
- Audio
- Moderation
- WebSocket
- Real-Time
- SDK
---
