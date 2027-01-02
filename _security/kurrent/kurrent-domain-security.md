---
api_specs:
- filename: kurrent-admin-api-openapi.yml
  format: yaml
  label: Kurrent Admin API
  slug: kurrent-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurrent/openapi/kurrent-admin-api-openapi.yml
- filename: kurrent-gossip-api-openapi.yml
  format: yaml
  label: Kurrent Gossip API
  slug: kurrent-gossip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurrent/openapi/kurrent-gossip-api-openapi.yml
- filename: kurrent-info-api-openapi.yml
  format: yaml
  label: Kurrent Info API
  slug: kurrent-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurrent/openapi/kurrent-info-api-openapi.yml
- filename: kurrent-projections-api-openapi.yml
  format: yaml
  label: Kurrent Projections API
  slug: kurrent-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurrent/openapi/kurrent-projections-api-openapi.yml
- filename: kurrent-statistics-api-openapi.yml
  format: yaml
  label: Kurrent Statistics API
  slug: kurrent-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurrent/openapi/kurrent-statistics-api-openapi.yml
- filename: kurrent-streams-api-openapi.yml
  format: yaml
  label: Kurrent Streams API
  slug: kurrent-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurrent/openapi/kurrent-streams-api-openapi.yml
- filename: kurrent-subscriptions-api-openapi.yml
  format: yaml
  label: Kurrent Subscriptions API
  slug: kurrent-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurrent/openapi/kurrent-subscriptions-api-openapi.yml
- filename: kurrent-users-api-openapi.yml
  format: yaml
  label: Kurrent Users API
  slug: kurrent-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurrent/openapi/kurrent-users-api-openapi.yml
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
  domain: kurrent.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 21 00:34:59 2027 GMT
  host: www.kurrent.io
  hsts: false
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
- cert_expires: Feb 25 23:00:25 2027 GMT
  host: docs.kurrent.io
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kurrent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kurrent, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kurrent
provider_slug: kurrent
slug: kurrent-domain-security
source_filename: kurrent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kurrent.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 00:34:59 2027 GMT\n  hsts: false\n- host: docs.kurrent.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:00:25 2027 GMT\n  hsts: false\ndomains:\n- domain: kurrent.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/kurrent/security/kurrent-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Database
- Event Sourcing
- Event Streaming
- Event-Driven Architecture
- CQRS
- Data Infrastructure
- Developer Tools
- Cloud
- Open Source
- gRPC
- AI Agents
---
