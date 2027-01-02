---
api_specs:
- filename: papercups-asyncapi.yml
  format: yaml
  label: Papercups Realtime Chat API (WebSocket / Phoenix Channels)
  slug: realtime-chat
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/papercups/asyncapi/papercups-asyncapi.yml
- filename: papercups-conversations-api-openapi.yml
  format: yaml
  label: Papercups Conversations API
  slug: papercups-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papercups/openapi/papercups-conversations-api-openapi.yml
- filename: papercups-customers-api-openapi.yml
  format: yaml
  label: Papercups Customers API
  slug: papercups-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papercups/openapi/papercups-customers-api-openapi.yml
- filename: papercups-messages-api-openapi.yml
  format: yaml
  label: Papercups Messages API
  slug: papercups-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papercups/openapi/papercups-messages-api-openapi.yml
- filename: papercups-users-api-openapi.yml
  format: yaml
  label: Papercups Users API
  slug: papercups-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papercups/openapi/papercups-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: papercups.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 22:10:42 2027 GMT
  host: papercups.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 09:40:13 2027 GMT
  host: docs.papercups.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.papercups.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Papercups Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Papercups, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Papercups
provider_slug: papercups
slug: papercups-domain-security
source_filename: papercups-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: papercups.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 22:10:42 2027 GMT\n  hsts: null\n- host: docs.papercups.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 09:40:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.papercups.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: papercups.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/papercups/security/papercups-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Customer Messaging
- Live Chat
- Open Source
- Support
- Intercom Alternative
- Real-Time
---
