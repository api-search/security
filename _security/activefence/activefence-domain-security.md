---
api_specs:
- filename: activefence-api-keys-api-openapi.yml
  format: yaml
  label: ActiveFence api keys API
  slug: activefence-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-api-keys-api-openapi.yml
- filename: activefence-collection-api-openapi.yml
  format: yaml
  label: ActiveFence Collection API
  slug: activefence-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-collection-api-openapi.yml
- filename: activefence-content-api-openapi.yml
  format: yaml
  label: ActiveFence Content API
  slug: activefence-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-content-api-openapi.yml
- filename: activefence-flags-api-openapi.yml
  format: yaml
  label: ActiveFence Flags API
  slug: activefence-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-flags-api-openapi.yml
- filename: activefence-users-api-openapi.yml
  format: yaml
  label: ActiveFence Users API
  slug: activefence-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-users-api-openapi.yml
- filename: activefence-wonderbuild-api-openapi.yml
  format: yaml
  label: ActiveFence Wonder Build API
  slug: activefence-wonderbuild-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-wonderbuild-api-openapi.yml
- filename: activefence-wonderfence-api-openapi.yml
  format: yaml
  label: ActiveFence Wonder Fence API
  slug: activefence-wonderfence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-wonderfence-api-openapi.yml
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
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: activefence.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - github
  - google
  - microsoft
  - notion
  - openai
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
  host: docs.activefence.com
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
name: ActiveFence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ActiveFence, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ActiveFence
provider_slug: activefence
slug: activefence-domain-security
source_filename: activefence-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alice.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:05:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.activefence.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: false\n- host: api.alice.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 18:21:18 2027 GMT\n  hsts: null\ndomains:\n- domain: alice.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - twilio\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: activefence.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - github\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/activefence/security/activefence-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Safety
- AI Security
- Trust and Safety
- Content Moderation
- Guardrails
- Red Teaming
- LLM Security
- Prompt Injection
- AI Governance
- Risk Scoring
- User Generated Content
- Child Safety
---
