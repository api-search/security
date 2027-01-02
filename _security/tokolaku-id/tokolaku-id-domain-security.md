---
api_specs:
- filename: tokolaku-id-channels-api-openapi.yml
  format: yaml
  label: Tokolaku Channels API
  slug: tokolaku-id-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-channels-api-openapi.yml
- filename: tokolaku-id-mcp-api-openapi.yml
  format: yaml
  label: Tokolaku MCP API
  slug: tokolaku-id-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-mcp-api-openapi.yml
- filename: tokolaku-id-messaging-api-openapi.yml
  format: yaml
  label: Tokolaku Messaging API
  slug: tokolaku-id-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-messaging-api-openapi.yml
- filename: tokolaku-id-sub-accounts-keys-api-openapi.yml
  format: yaml
  label: Tokolaku Sub-accounts & Keys API
  slug: tokolaku-id-sub-accounts-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-sub-accounts-keys-api-openapi.yml
- filename: tokolaku-id-subscription-api-openapi.yml
  format: yaml
  label: Tokolaku Subscription API
  slug: tokolaku-id-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-subscription-api-openapi.yml
- filename: tokolaku-id-webhooks-api-openapi.yml
  format: yaml
  label: Tokolaku Webhooks API
  slug: tokolaku-id-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-webhooks-api-openapi.yml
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
  domain: tokolaku.id
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 10:13:29 2027 GMT
  host: tokolaku.id
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 12 10:13:29 2027 GMT
  host: api.tokolaku.id
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tokolaku Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tokolaku, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tokolaku
provider_slug: tokolaku-id
slug: tokolaku-id-domain-security
source_filename: tokolaku-id-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tokolaku.id\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:13:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tokolaku.id\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:13:29 2027 GMT\n  hsts: null\ndomains:\n- domain: tokolaku.id\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tokolaku-id/security/tokolaku-id-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Chatbots
- Omnichannel
- UMKM
- Indonesia
- Automation
---
