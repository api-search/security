---
api_specs:
- filename: blocksurvey-io-contact-api-openapi.yml
  format: yaml
  label: BlockSurvey Contact API
  slug: blocksurvey-io-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-contact-api-openapi.yml
- filename: blocksurvey-io-contacts-api-openapi.yml
  format: yaml
  label: BlockSurvey Contacts API
  slug: blocksurvey-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-contacts-api-openapi.yml
- filename: blocksurvey-io-hooks-api-openapi.yml
  format: yaml
  label: BlockSurvey Hooks API
  slug: blocksurvey-io-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-hooks-api-openapi.yml
- filename: blocksurvey-io-lists-api-openapi.yml
  format: yaml
  label: BlockSurvey Lists API
  slug: blocksurvey-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-lists-api-openapi.yml
- filename: blocksurvey-io-me-api-openapi.yml
  format: yaml
  label: BlockSurvey Me API
  slug: blocksurvey-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-me-api-openapi.yml
- filename: blocksurvey-io-oauth-api-openapi.yml
  format: yaml
  label: BlockSurvey OAuth API
  slug: blocksurvey-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-oauth-api-openapi.yml
- filename: blocksurvey-io-responses-api-openapi.yml
  format: yaml
  label: BlockSurvey Responses API
  slug: blocksurvey-io-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-responses-api-openapi.yml
- filename: blocksurvey-io-survey-api-openapi.yml
  format: yaml
  label: BlockSurvey Survey API
  slug: blocksurvey-io-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-survey-api-openapi.yml
- filename: blocksurvey-io-surveys-api-openapi.yml
  format: yaml
  label: BlockSurvey Surveys API
  slug: blocksurvey-io-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-surveys-api-openapi.yml
- filename: blocksurvey-io-workspaces-api-openapi.yml
  format: yaml
  label: BlockSurvey Workspaces API
  slug: blocksurvey-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-workspaces-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blocksurvey.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Mar  4 03:11:38 2027 GMT
  host: blocksurvey.io
  hsts: true
  hsts_max_age: 0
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
name: BlockSurvey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlockSurvey, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BlockSurvey
provider_slug: blocksurvey-io
slug: blocksurvey-io-domain-security
source_filename: blocksurvey-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blocksurvey.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:11:38 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: blocksurvey.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blocksurvey-io/security/blocksurvey-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Surveys
- Forms
- Encryption
- Privacy
- Market Research
- MCP
- Webhook
- Artificial Intelligence
---
