---
api_specs:
- filename: opsmill-artifact-api-openapi.yml
  format: yaml
  label: OpsMill Artifact API
  slug: opsmill-artifact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-artifact-api-openapi.yml
- filename: opsmill-auth-api-openapi.yml
  format: yaml
  label: OpsMill Auth API
  slug: opsmill-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-auth-api-openapi.yml
- filename: opsmill-config-api-openapi.yml
  format: yaml
  label: OpsMill Config API
  slug: opsmill-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-config-api-openapi.yml
- filename: opsmill-diff-api-openapi.yml
  format: yaml
  label: OpsMill Diff API
  slug: opsmill-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-diff-api-openapi.yml
- filename: opsmill-file-api-openapi.yml
  format: yaml
  label: OpsMill File API
  slug: opsmill-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-file-api-openapi.yml
- filename: opsmill-info-api-openapi.yml
  format: yaml
  label: OpsMill Info API
  slug: opsmill-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-info-api-openapi.yml
- filename: opsmill-menu-api-openapi.yml
  format: yaml
  label: OpsMill Menu API
  slug: opsmill-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-menu-api-openapi.yml
- filename: opsmill-oidc-api-openapi.yml
  format: yaml
  label: OpsMill Oidc API
  slug: opsmill-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-oidc-api-openapi.yml
- filename: opsmill-query-api-openapi.yml
  format: yaml
  label: OpsMill Query API
  slug: opsmill-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-query-api-openapi.yml
- filename: opsmill-schema-api-openapi.yml
  format: yaml
  label: OpsMill Schema API
  slug: opsmill-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-schema-api-openapi.yml
- filename: opsmill-schema-graphql-api-openapi.yml
  format: yaml
  label: OpsMill Schema.graphql API
  slug: opsmill-schema-graphql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-schema-graphql-api-openapi.yml
- filename: opsmill-storage-api-openapi.yml
  format: yaml
  label: OpsMill Storage API
  slug: opsmill-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-storage-api-openapi.yml
- filename: opsmill-telemetry-api-openapi.yml
  format: yaml
  label: OpsMill Telemetry API
  slug: opsmill-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-telemetry-api-openapi.yml
- filename: opsmill-transform-api-openapi.yml
  format: yaml
  label: OpsMill Transform API
  slug: opsmill-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-transform-api-openapi.yml
- filename: opsmill-oauth2-api-openapi.yml
  format: yaml
  label: OpsMill Oauth2 API
  slug: opsmill-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsmill/openapi/opsmill-oauth2-api-openapi.yml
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
  domain: opsmill.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - notion
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: infrahub.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 01:02:17 2027 GMT
  host: opsmill.com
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
- cert_expires: Feb  2 16:19:50 2027 GMT
  host: docs.infrahub.app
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
- cert_expires: Jan 30 08:29:29 2027 GMT
  host: sandbox.infrahub.app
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpsMill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpsMill, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpsMill
provider_slug: opsmill
slug: opsmill-domain-security
source_filename: opsmill-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opsmill.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 01:02:17 2027 GMT\n  hsts: false\n- host: docs.infrahub.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:19:50 2027 GMT\n  hsts: false\n- host: sandbox.infrahub.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 08:29:29 2027 GMT\n  hsts: false\ndomains:\n- domain: opsmill.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n\
  \  - google\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: infrahub.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opsmill/security/opsmill-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Infrastructure Saas
- Network Automation
- Source of Truth
- Data Management
- GraphQL
- DevOps
- Configuration Management
- AIOps
- Open Source
---
