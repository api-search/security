---
api_specs:
- filename: speakeasy-artifacts-api-openapi.yml
  format: yaml
  label: Speakeasy Artifacts API
  slug: speakeasy-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-artifacts-api-openapi.yml
- filename: speakeasy-auth-api-openapi.yml
  format: yaml
  label: Speakeasy Auth API
  slug: speakeasy-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-auth-api-openapi.yml
- filename: speakeasy-codesamples-api-openapi.yml
  format: yaml
  label: Speakeasy CodeSamples API
  slug: speakeasy-codesamples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-codesamples-api-openapi.yml
- filename: speakeasy-events-api-openapi.yml
  format: yaml
  label: Speakeasy Events API
  slug: speakeasy-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-events-api-openapi.yml
- filename: speakeasy-github-api-openapi.yml
  format: yaml
  label: Speakeasy Github API
  slug: speakeasy-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-github-api-openapi.yml
- filename: speakeasy-organizations-api-openapi.yml
  format: yaml
  label: Speakeasy Organizations API
  slug: speakeasy-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-organizations-api-openapi.yml
- filename: speakeasy-publishingtokens-api-openapi.yml
  format: yaml
  label: Speakeasy PublishingTokens API
  slug: speakeasy-publishingtokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-publishingtokens-api-openapi.yml
- filename: speakeasy-reports-api-openapi.yml
  format: yaml
  label: Speakeasy Reports API
  slug: speakeasy-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-reports-api-openapi.yml
- filename: speakeasy-schemastore-api-openapi.yml
  format: yaml
  label: Speakeasy SchemaStore API
  slug: speakeasy-schemastore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-schemastore-api-openapi.yml
- filename: speakeasy-subscriptions-api-openapi.yml
  format: yaml
  label: Speakeasy Subscriptions API
  slug: speakeasy-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-subscriptions-api-openapi.yml
- filename: speakeasy-suggest-api-openapi.yml
  format: yaml
  label: Speakeasy Suggest API
  slug: speakeasy-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-suggest-api-openapi.yml
- filename: speakeasy-workspaces-api-openapi.yml
  format: yaml
  label: Speakeasy Workspaces API
  slug: speakeasy-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-workspaces-api-openapi.yml
- filename: speakeasy-short-urls-api-openapi.yml
  format: yaml
  label: Speakeasy Short URLs API
  slug: speakeasy-short-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeasy/openapi/speakeasy-short-urls-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: speakeasy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - openai
hosts:
- cert_expires: Mar 16 16:07:59 2027 GMT
  host: www.speakeasy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 17:05:37 2027 GMT
  host: api.prod.speakeasy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Speakeasy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Speakeasy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Speakeasy
provider_slug: speakeasy
slug: speakeasy-domain-security
source_filename: speakeasy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.speakeasy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 16:07:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.prod.speakeasy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:05:37 2027 GMT\n  hsts: null\ndomains:\n- domain: speakeasy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/speakeasy/security/speakeasy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Documentation
- MCP
- Platform
- SDK
- Terraform
- Testing
- SDK Generation
- A2A
- OpenAPI
---
