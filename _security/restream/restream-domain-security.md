---
api_specs:
- filename: restream-channels-api-openapi.yml
  format: yaml
  label: Restream Channels API
  slug: restream-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restream/openapi/restream-channels-api-openapi.yml
- filename: restream-events-api-openapi.yml
  format: yaml
  label: Restream Events API
  slug: restream-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restream/openapi/restream-events-api-openapi.yml
- filename: restream-platforms-api-openapi.yml
  format: yaml
  label: Restream Platforms API
  slug: restream-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restream/openapi/restream-platforms-api-openapi.yml
- filename: restream-stream-keys-api-openapi.yml
  format: yaml
  label: Restream Stream Keys API
  slug: restream-stream-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restream/openapi/restream-stream-keys-api-openapi.yml
- filename: restream-user-api-openapi.yml
  format: yaml
  label: Restream User API
  slug: restream-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restream/openapi/restream-user-api-openapi.yml
- filename: restream-openapi-generated.yml
  format: yaml
  label: Restream API
  slug: restream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restream/openapi/_ae-authored/restream-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: restream.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - notion
  - openai
hosts:
- cert_expires: May  3 23:59:59 2027 GMT
  host: restream.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  3 23:59:59 2027 GMT
  host: developers.restream.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 04:30:15 2027 GMT
  host: streaming.api.restream.io
  hsts: null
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
name: Restream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Restream, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Restream
provider_slug: restream
slug: restream-domain-security
source_filename: restream-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: restream.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.restream.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: streaming.api.restream.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:30:15 2027 GMT\n  hsts: null\ndomains:\n- domain: restream.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\
  \n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/restream/security/restream-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Broadcast
- Chat
- Content Delivery
- Live Streaming
- Multistreaming
- Video Streaming
- WebSocket
- MCP
---
