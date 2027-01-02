---
api_specs:
- filename: dyte-meetings-api-openapi.yml
  format: yaml
  label: Dyte Meetings API
  slug: dyte-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyte/openapi/dyte-meetings-api-openapi.yml
- filename: dyte-participants-api-openapi.yml
  format: yaml
  label: Dyte Participants API
  slug: dyte-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyte/openapi/dyte-participants-api-openapi.yml
- filename: dyte-recordings-api-openapi.yml
  format: yaml
  label: Dyte Recordings API
  slug: dyte-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyte/openapi/dyte-recordings-api-openapi.yml
- filename: dyte-sessions-api-openapi.yml
  format: yaml
  label: Dyte Sessions API
  slug: dyte-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyte/openapi/dyte-sessions-api-openapi.yml
- filename: dyte-webhooks-api-openapi.yml
  format: yaml
  label: Dyte Webhooks API
  slug: dyte-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyte/openapi/dyte-webhooks-api-openapi.yml
- filename: dyte-live-streams-api-openapi.yml
  format: yaml
  label: Dyte Live Streams API
  slug: dyte-live-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyte/openapi/dyte-live-streams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dyte.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 00:48:27 2027 GMT
  host: dyte.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 04:08:51 2027 GMT
  host: docs.dyte.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 15:09:44 2027 GMT
  host: api.dyte.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dyte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dyte, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Dyte
provider_slug: dyte
slug: dyte-domain-security
source_filename: dyte-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dyte.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 00:48:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.dyte.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 04:08:51 2027 GMT\n  hsts: false\n- host: api.dyte.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:09:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: dyte.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dyte/security/dyte-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Video
- Voice
- Real-Time
- WebRTC
- SDK
- Communications
---
