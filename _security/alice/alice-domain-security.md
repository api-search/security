---
api_specs:
- filename: alice-api-keys-api-openapi.yml
  format: yaml
  label: Alice api keys API
  slug: alice-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-api-keys-api-openapi.yml
- filename: alice-collection-api-openapi.yml
  format: yaml
  label: Alice Collection API
  slug: alice-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-collection-api-openapi.yml
- filename: alice-content-api-openapi.yml
  format: yaml
  label: Alice Content API
  slug: alice-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-content-api-openapi.yml
- filename: alice-flags-api-openapi.yml
  format: yaml
  label: Alice Flags API
  slug: alice-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-flags-api-openapi.yml
- filename: alice-users-api-openapi.yml
  format: yaml
  label: Alice Users API
  slug: alice-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-users-api-openapi.yml
- filename: alice-wonderbuild-api-openapi.yml
  format: yaml
  label: Alice WonderBuild API
  slug: alice-wonderbuild-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-wonderbuild-api-openapi.yml
- filename: alice-wonderfence-api-openapi.yml
  format: yaml
  label: Alice WonderFence API
  slug: alice-wonderfence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-wonderfence-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alice.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
  - openai
  - twilio
hosts:
- cert_expires: Jan 20 10:05:01 2027 GMT
  host: alice.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 11 23:59:59 2027 GMT
  host: docs.alice.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 18:21:18 2027 GMT
  host: api.alice.io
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
name: Alice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alice, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Alice
provider_slug: alice
slug: alice-domain-security
source_filename: alice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alice.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:05:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.alice.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: false\n- host: api.alice.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 18:21:18 2027 GMT\n  hsts: null\ndomains:\n- domain: alice.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - twilio\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alice/security/alice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Developer Tools
- AI Security
- AI Safety
- Content Moderation
- Trust and Safety
- LLM Guardrails
- Red Teaming
- Generative AI
---
