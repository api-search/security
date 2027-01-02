---
api_specs:
- filename: talkjs-conversations-api-openapi.yml
  format: yaml
  label: TalkJS Conversations API
  slug: talkjs-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-conversations-api-openapi.yml
- filename: talkjs-import-api-openapi.yml
  format: yaml
  label: TalkJS Import API
  slug: talkjs-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-import-api-openapi.yml
- filename: talkjs-messages-api-openapi.yml
  format: yaml
  label: TalkJS Messages API
  slug: talkjs-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-messages-api-openapi.yml
- filename: talkjs-participants-api-openapi.yml
  format: yaml
  label: TalkJS Participants API
  slug: talkjs-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-participants-api-openapi.yml
- filename: talkjs-users-api-openapi.yml
  format: yaml
  label: TalkJS Users API
  slug: talkjs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-users-api-openapi.yml
- filename: talkjs-app-metadata-api-openapi.yml
  format: yaml
  label: TalkJS App metadata API
  slug: talkjs-app-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-app-metadata-api-openapi.yml
- filename: talkjs-batch-operations-api-openapi.yml
  format: yaml
  label: TalkJS Batch operations API
  slug: talkjs-batch-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-batch-operations-api-openapi.yml
- filename: talkjs-files-api-openapi.yml
  format: yaml
  label: TalkJS Files API
  slug: talkjs-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-files-api-openapi.yml
- filename: talkjs-notifications-api-openapi.yml
  format: yaml
  label: TalkJS Notifications API
  slug: talkjs-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-notifications-api-openapi.yml
- filename: talkjs-participation-api-openapi.yml
  format: yaml
  label: TalkJS Participation API
  slug: talkjs-participation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-participation-api-openapi.yml
- filename: talkjs-user-presence-api-openapi.yml
  format: yaml
  label: TalkJS User presence API
  slug: talkjs-user-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-user-presence-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: talkjs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 22:32:51 2027 GMT
  host: talkjs.com
  hsts: true
  hsts_max_age: 631138519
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
- cert_expires: Mar  3 21:03:57 2027 GMT
  host: api.talkjs.com
  hsts: true
  hsts_max_age: 631138519
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TalkJS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TalkJS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TalkJS
provider_slug: talkjs
slug: talkjs-domain-security
source_filename: talkjs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: talkjs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 22:32:51 2027 GMT\n  hsts: true\n  hsts_max_age: 631138519\n- host: api.talkjs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:03:57 2027 GMT\n  hsts: true\n  hsts_max_age: 631138519\ndomains:\n- domain: talkjs.com\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/talkjs/security/talkjs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Chat
- Messaging
- Communications
- SDK
- Webhook
---
