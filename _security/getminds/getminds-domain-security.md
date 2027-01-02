---
api_specs:
- filename: getminds-agent-runs-api-openapi.yml
  format: yaml
  label: Minds Agent Runs API
  slug: getminds-agent-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-agent-runs-api-openapi.yml
- filename: getminds-api-keys-api-openapi.yml
  format: yaml
  label: Minds API Keys API
  slug: getminds-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-api-keys-api-openapi.yml
- filename: getminds-audiences-api-openapi.yml
  format: yaml
  label: Minds Audiences API
  slug: getminds-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-audiences-api-openapi.yml
- filename: getminds-auth-api-openapi.yml
  format: yaml
  label: Minds Auth API
  slug: getminds-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-auth-api-openapi.yml
- filename: getminds-chat-api-openapi.yml
  format: yaml
  label: Minds Chat API
  slug: getminds-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-chat-api-openapi.yml
- filename: getminds-knowledge-api-openapi.yml
  format: yaml
  label: Minds Knowledge API
  slug: getminds-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-knowledge-api-openapi.yml
- filename: getminds-meta-api-openapi.yml
  format: yaml
  label: Minds Meta API
  slug: getminds-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-meta-api-openapi.yml
- filename: getminds-minds-api-openapi.yml
  format: yaml
  label: Minds Minds API
  slug: getminds-minds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-minds-api-openapi.yml
- filename: getminds-models-api-openapi.yml
  format: yaml
  label: Minds Models API
  slug: getminds-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-models-api-openapi.yml
- filename: getminds-research-api-openapi.yml
  format: yaml
  label: Minds Research API
  slug: getminds-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-research-api-openapi.yml
- filename: getminds-studies-api-openapi.yml
  format: yaml
  label: Minds Studies API
  slug: getminds-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-studies-api-openapi.yml
- filename: getminds-study-drafts-api-openapi.yml
  format: yaml
  label: Minds Study Drafts API
  slug: getminds-study-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-study-drafts-api-openapi.yml
- filename: getminds-study-runs-api-openapi.yml
  format: yaml
  label: Minds Study Runs API
  slug: getminds-study-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-study-runs-api-openapi.yml
- filename: getminds-study-templates-api-openapi.yml
  format: yaml
  label: Minds Study Templates API
  slug: getminds-study-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-study-templates-api-openapi.yml
- filename: getminds-acp-api-openapi.yml
  format: yaml
  label: Minds ACP API
  slug: getminds-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-acp-api-openapi.yml
- filename: getminds-billing-api-openapi.yml
  format: yaml
  label: Minds Billing API
  slug: getminds-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-billing-api-openapi.yml
- filename: getminds-events-api-openapi.yml
  format: yaml
  label: Minds Events API
  slug: getminds-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-events-api-openapi.yml
- filename: getminds-integrations-api-openapi.yml
  format: yaml
  label: Minds Integrations API
  slug: getminds-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-integrations-api-openapi.yml
- filename: getminds-support-api-openapi.yml
  format: yaml
  label: Minds Support API
  slug: getminds-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-support-api-openapi.yml
- filename: getminds-uploads-api-openapi.yml
  format: yaml
  label: Minds Uploads API
  slug: getminds-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: getminds.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 11:24:05 2027 GMT
  host: getminds.ai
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
- cert_expires: Feb  4 11:53:10 2027 GMT
  host: api.getminds.ai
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
name: Minds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Minds, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Minds
provider_slug: getminds
slug: getminds-domain-security
source_filename: getminds-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getminds.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:24:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.getminds.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 11:53:10 2027 GMT\n  hsts: false\ndomains:\n- domain: getminds.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getminds/security/getminds-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Synthetic Research
- Market Research
- Surveys
- User Research
- Marketing Analytics
- AI Personas
- MCP
- Agent-Native
- GDPR
---
