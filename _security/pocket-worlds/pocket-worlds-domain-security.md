---
api_specs:
- filename: pocket-worlds-conversations-api-openapi.yml
  format: yaml
  label: Pocket Worlds Conversations API
  slug: pocket-worlds-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-conversations-api-openapi.yml
- filename: pocket-worlds-grabs-api-openapi.yml
  format: yaml
  label: Pocket Worlds Grabs API
  slug: pocket-worlds-grabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-grabs-api-openapi.yml
- filename: pocket-worlds-items-api-openapi.yml
  format: yaml
  label: Pocket Worlds Items API
  slug: pocket-worlds-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-items-api-openapi.yml
- filename: pocket-worlds-posts-api-openapi.yml
  format: yaml
  label: Pocket Worlds Posts API
  slug: pocket-worlds-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-posts-api-openapi.yml
- filename: pocket-worlds-rooms-api-openapi.yml
  format: yaml
  label: Pocket Worlds Rooms API
  slug: pocket-worlds-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-rooms-api-openapi.yml
- filename: pocket-worlds-users-api-openapi.yml
  format: yaml
  label: Pocket Worlds Users API
  slug: pocket-worlds-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocket-worlds/openapi/pocket-worlds-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pocketworlds.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: May 23 19:44:06 2027 GMT
  host: pocketworlds.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pocket Worlds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pocket Worlds, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pocket Worlds
provider_slug: pocket-worlds
slug: pocket-worlds-domain-security
source_filename: pocket-worlds-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pocketworlds.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 19:44:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pocketworlds.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pocket-worlds/security/pocket-worlds-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Gaming
- Virtual Worlds
- Social
- Avatars
- Metaverse
- Creator Economy
- Bots
---
