---
api_specs:
- filename: atproto-actor-api-openapi.yml
  format: yaml
  label: AT Protocol Actor API
  slug: atproto-actor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atproto/openapi/atproto-actor-api-openapi.yml
- filename: atproto-feed-api-openapi.yml
  format: yaml
  label: AT Protocol Feed API
  slug: atproto-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atproto/openapi/atproto-feed-api-openapi.yml
- filename: atproto-graph-api-openapi.yml
  format: yaml
  label: AT Protocol Graph API
  slug: atproto-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atproto/openapi/atproto-graph-api-openapi.yml
- filename: atproto-identity-api-openapi.yml
  format: yaml
  label: AT Protocol Identity API
  slug: atproto-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atproto/openapi/atproto-identity-api-openapi.yml
- filename: atproto-notification-api-openapi.yml
  format: yaml
  label: AT Protocol Notification API
  slug: atproto-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atproto/openapi/atproto-notification-api-openapi.yml
- filename: atproto-repo-api-openapi.yml
  format: yaml
  label: AT Protocol Repo API
  slug: atproto-repo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atproto/openapi/atproto-repo-api-openapi.yml
- filename: atproto-server-api-openapi.yml
  format: yaml
  label: AT Protocol Server API
  slug: atproto-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atproto/openapi/atproto-server-api-openapi.yml
- filename: atproto-sync-api-openapi.yml
  format: yaml
  label: AT Protocol Sync API
  slug: atproto-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atproto/openapi/atproto-sync-api-openapi.yml
- filename: at-protocol-asyncapi.yml
  format: yaml
  label: AT Protocol Relay & Firehose
  slug: relay-firehose
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/at-protocol/refs/heads/main/asyncapi/at-protocol-asyncapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: atproto.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bsky.network
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 23:25:05 2027 GMT
  host: atproto.com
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
- cert_expires: Mar 10 23:02:08 2027 GMT
  host: jetstream1.us-east.bsky.network
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 14:40:51 2027 GMT
  host: public.api.bsky.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AT Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AT Protocol, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AT Protocol
provider_slug: atproto
slug: atproto-domain-security
source_filename: atproto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: atproto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:25:05 2027 GMT\n  hsts: false\n- host: jetstream1.us-east.bsky.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:02:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: public.api.bsky.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 14:40:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: atproto.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bsky.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atproto/security/atproto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Network
- Decentralized
- Federated
- Open Source
- Bluesky
- Fediverse
- Identity
- XRPC
- Lexicon
---
