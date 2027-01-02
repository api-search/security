---
api_specs:
- filename: transcend-io-consent-api-openapi.yml
  format: yaml
  label: Transcend Consent API
  slug: transcend-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcend-io/openapi/transcend-io-consent-api-openapi.yml
- filename: transcend-io-custom-integration-api-openapi.yml
  format: yaml
  label: Transcend Custom Integration API
  slug: transcend-io-custom-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcend-io/openapi/transcend-io-custom-integration-api-openapi.yml
- filename: transcend-io-data-subject-request-api-openapi.yml
  format: yaml
  label: Transcend Data Subject Request API
  slug: transcend-io-data-subject-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcend-io/openapi/transcend-io-data-subject-request-api-openapi.yml
- filename: transcend-io-llm-classifier-api-openapi.yml
  format: yaml
  label: Transcend LLM Classifier API
  slug: transcend-io-llm-classifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcend-io/openapi/transcend-io-llm-classifier-api-openapi.yml
- filename: transcend-io-preferences-api-openapi.yml
  format: yaml
  label: Transcend Preferences API
  slug: transcend-io-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcend-io/openapi/transcend-io-preferences-api-openapi.yml
- filename: transcend-io-preflight-api-openapi.yml
  format: yaml
  label: Transcend Preflight API
  slug: transcend-io-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcend-io/openapi/transcend-io-preflight-api-openapi.yml
- filename: transcend-io-public-keys-api-openapi.yml
  format: yaml
  label: Transcend Public Keys API
  slug: transcend-io-public-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcend-io/openapi/transcend-io-public-keys-api-openapi.yml
- filename: transcend-io-transcend-api-api-openapi.yml
  format: yaml
  label: Transcend API
  slug: transcend-io-transcend-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcend-io/openapi/transcend-io-transcend-api-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: transcend.io
  mta_sts: false
  mx: 5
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
  - zoom
hosts:
- cert_expires: Jan 17 17:35:48 2027 GMT
  host: transcend.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 19:19:45 2027 GMT
  host: docs.transcend.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: api.transcend.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Transcend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transcend, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Transcend
provider_slug: transcend-io
slug: transcend-io-domain-security
source_filename: transcend-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transcend.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:35:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.transcend.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 19:19:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.transcend.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: transcend.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transcend-io/security/transcend-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transcend
- Privacy
- Data Governance
- Consent
- Preference Management
- DSR
- Data Inventory
- AI Governance
- GDPR
- CCPA
- Compliance
- Webhook
- GraphQL
- MCP
- SDK
- Terraform
- Helm
---
