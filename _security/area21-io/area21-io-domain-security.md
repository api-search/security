---
api_specs:
- filename: area21-io-decisions-api-openapi.yml
  format: yaml
  label: Area21 Decisions API
  slug: area21-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-decisions-api-openapi.yml
- filename: area21-io-embeddings-api-openapi.yml
  format: yaml
  label: Area21 Embeddings API
  slug: area21-io-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-embeddings-api-openapi.yml
- filename: area21-io-models-api-openapi.yml
  format: yaml
  label: Area21 Models API
  slug: area21-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-models-api-openapi.yml
- filename: area21-io-moderations-api-openapi.yml
  format: yaml
  label: Area21 Moderations API
  slug: area21-io-moderations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-moderations-api-openapi.yml
- filename: area21-io-provider-api-openapi.yml
  format: yaml
  label: Area21 Provider API
  slug: area21-io-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-provider-api-openapi.yml
- filename: area21-io-systemone-api-openapi.yml
  format: yaml
  label: Area21 Systemone API
  slug: area21-io-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-systemone-api-openapi.yml
- filename: area21-io-chat-completions-api-openapi.yml
  format: yaml
  label: Area21 Chat Completions API
  slug: area21-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: area21.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 06:58:54 2027 GMT
  host: area21.io
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Area21 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Area21, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Area21
provider_slug: area21-io
slug: area21-io-domain-security
source_filename: area21-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: area21.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 06:58:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: area21.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/area21-io/security/area21-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- Embeddings
- MCP
- x402
- Pricing
- Product Studio
---
