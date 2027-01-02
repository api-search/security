---
api_specs:
- filename: google-chat-spaces-api-openapi.yml
  format: yaml
  label: Google Chat Spaces API
  slug: google-chat-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chat/openapi/google-chat-spaces-api-openapi.yml
- filename: google-chat-media-api-openapi.yml
  format: yaml
  label: Google Chat Chat Media API
  slug: google-chat-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chat/openapi/google-chat-media-api-openapi.yml
- filename: google-chat-users-api-openapi.yml
  format: yaml
  label: Google Chat Chat Users API
  slug: google-chat-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chat/openapi/google-chat-users-api-openapi.yml
- filename: google-chat-google-chat-api-api-openapi.yml
  format: yaml
  label: Google Chat Google Chat API
  slug: google-chat-google-chat-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chat/openapi/google-chat-google-chat-api-api-openapi.yml
- filename: google-chat-members-api-openapi.yml
  format: yaml
  label: Google Chat Members API
  slug: google-chat-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chat/openapi/google-chat-members-api-openapi.yml
- filename: google-chat-messages-api-openapi.yml
  format: yaml
  label: Google Chat Messages API
  slug: google-chat-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chat/openapi/google-chat-messages-api-openapi.yml
- filename: google-chat-reactions-api-openapi.yml
  format: yaml
  label: Google Chat Reactions API
  slug: google-chat-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chat/openapi/google-chat-reactions-api-openapi.yml
- filename: google-chat-spaces-setup-api-openapi.yml
  format: yaml
  label: Google Chat Spaces:setup API
  slug: google-chat-spaces-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chat/openapi/google-chat-spaces-setup-api-openapi.yml
- filename: google-chat-custom-emojis-api-openapi.yml
  format: yaml
  label: Google Chat Custom Emojis API
  slug: google-chat-custom-emojis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chat/openapi/google-chat-custom-emojis-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: google.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: googleapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 22 08:37:03 2027 GMT
  host: www.google.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: developers.google.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:36:04 2027 GMT
  host: chat.googleapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Google Chat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google Chat, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Google Chat
provider_slug: google-chat
slug: google-chat-domain-security
source_filename: google-chat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.google.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:37:03 2027 GMT\n  hsts: false\n- host: developers.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: chat.googleapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:36:04 2027 GMT\n  hsts: null\ndomains:\n- domain: google.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: googleapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/google-chat/security/google-chat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Chat
- Collaboration
- Google
- Google Workspace
- Messaging
- Spaces
---
