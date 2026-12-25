---
api_specs:
- filename: turngate-accounts-api-openapi.yml
  format: yaml
  label: Turngate Accounts API
  slug: turngate-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-accounts-api-openapi.yml
- filename: turngate-core-api-openapi.yml
  format: yaml
  label: Turngate Core API
  slug: turngate-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-core-api-openapi.yml
- filename: turngate-eventtype-count-api-openapi.yml
  format: yaml
  label: Turngate Eventtype Count API
  slug: turngate-eventtype-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-eventtype-count-api-openapi.yml
- filename: turngate-integrations-api-openapi.yml
  format: yaml
  label: Turngate Integrations API
  slug: turngate-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-integrations-api-openapi.yml
- filename: turngate-sync-labels-api-openapi.yml
  format: yaml
  label: Turngate Sync Labels API
  slug: turngate-sync-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-sync-labels-api-openapi.yml
- filename: turngate-tagged-eventtype-api-openapi.yml
  format: yaml
  label: Turngate Tagged Eventtype API
  slug: turngate-tagged-eventtype-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-tagged-eventtype-api-openapi.yml
- filename: turngate-tags-api-openapi.yml
  format: yaml
  label: Turngate Tags API
  slug: turngate-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-tags-api-openapi.yml
- filename: turngate-tags-by-integration-api-openapi.yml
  format: yaml
  label: Turngate Tags By Integration API
  slug: turngate-tags-by-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-tags-by-integration-api-openapi.yml
- filename: turngate-data-source-api-openapi.yml
  format: yaml
  label: Turngate Data Source API
  slug: turngate-data-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-data-source-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: turngate.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - openai
  - stripe
hosts:
- cert_expires: Jan 27 04:20:23 2027 GMT
  host: www.turngate.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Turngate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turngate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Turngate
provider_slug: turngate
slug: turngate-domain-security
source_filename: turngate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.turngate.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 04:20:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: turngate.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turngate/security/turngate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security
- SIEM
- SaaS Security
- AI Agents
- Audit Logs
- Threat Detection
---
