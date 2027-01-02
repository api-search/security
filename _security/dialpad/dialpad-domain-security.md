---
api_specs:
- filename: dialpad-calls-api-openapi.yml
  format: yaml
  label: Dialpad Calls API
  slug: dialpad-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-calls-api-openapi.yml
- filename: dialpad-users-api-openapi.yml
  format: yaml
  label: Dialpad Users API
  slug: dialpad-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-users-api-openapi.yml
- filename: dialpad-asyncapi.yml
  format: yaml
  label: Dialpad Webhooks API
  slug: dialpad-webhooks-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-asyncapi.yml
- filename: dialpad-calls-api-openapi.yml
  format: yaml
  label: Dialpad Calls API
  slug: dialpad-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-calls-api-openapi.yml
- filename: dialpad-contacts-api-openapi.yml
  format: yaml
  label: Dialpad Contacts API
  slug: dialpad-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-contacts-api-openapi.yml
- filename: dialpad-offices-api-openapi.yml
  format: yaml
  label: Dialpad Offices API
  slug: dialpad-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-offices-api-openapi.yml
- filename: dialpad-recordings-api-openapi.yml
  format: yaml
  label: Dialpad Recordings API
  slug: dialpad-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-recordings-api-openapi.yml
- filename: dialpad-rooms-api-openapi.yml
  format: yaml
  label: Dialpad Rooms API
  slug: dialpad-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-rooms-api-openapi.yml
- filename: dialpad-subscriptions-api-openapi.yml
  format: yaml
  label: Dialpad Subscriptions API
  slug: dialpad-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-subscriptions-api-openapi.yml
- filename: dialpad-transcripts-api-openapi.yml
  format: yaml
  label: Dialpad Transcripts API
  slug: dialpad-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-transcripts-api-openapi.yml
- filename: dialpad-users-api-openapi.yml
  format: yaml
  label: Dialpad Users API
  slug: dialpad-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-users-api-openapi.yml
- filename: dialpad-webhooks-api-openapi.yml
  format: yaml
  label: Dialpad Webhooks API
  slug: dialpad-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialpad/openapi/dialpad-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:dns-admin@dialpad.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dialpad.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - hubspot
  - microsoft
  - miro
  - openai
  - slack
  - stripe
  - zoom
hosts:
- cert_expires: Jan 23 12:04:59 2027 GMT
  host: www.dialpad.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 16:37:35 2027 GMT
  host: developers.dialpad.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: dialpad.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dialpad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dialpad, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dialpad
provider_slug: dialpad
slug: dialpad-domain-security
source_filename: dialpad-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dialpad.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 12:04:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.dialpad.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:37:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dialpad.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dialpad.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 iodef \"mailto:dns-admin@dialpad.com\"\n  - 0 issue\
  \ \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dialpad/security/dialpad-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Communications
- Voice
- Artificial Intelligence
- Contact Center
- UCaaS
---
