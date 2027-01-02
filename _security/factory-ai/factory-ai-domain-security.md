---
api_specs:
- filename: factory-ai-authentication-api-openapi.yml
  format: yaml
  label: Factory Authentication API
  slug: factory-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-authentication-api-openapi.yml
- filename: factory-ai-automations-api-openapi.yml
  format: yaml
  label: Factory Automations API
  slug: factory-ai-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-automations-api-openapi.yml
- filename: factory-ai-computers-api-openapi.yml
  format: yaml
  label: Factory Computers API
  slug: factory-ai-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-computers-api-openapi.yml
- filename: factory-ai-droid-api-openapi.yml
  format: yaml
  label: Factory Droid API
  slug: factory-ai-droid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-droid-api-openapi.yml
- filename: factory-ai-environments-api-openapi.yml
  format: yaml
  label: Factory Environments API
  slug: factory-ai-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-environments-api-openapi.yml
- filename: factory-ai-health-api-openapi.yml
  format: yaml
  label: Factory Health API
  slug: factory-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-health-api-openapi.yml
- filename: factory-ai-integrations-api-openapi.yml
  format: yaml
  label: Factory Integrations API
  slug: factory-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-integrations-api-openapi.yml
- filename: factory-ai-machine-templates-api-openapi.yml
  format: yaml
  label: Factory Machine Templates API
  slug: factory-ai-machine-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-machine-templates-api-openapi.yml
- filename: factory-ai-organization-api-openapi.yml
  format: yaml
  label: Factory Organization API
  slug: factory-ai-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-organization-api-openapi.yml
- filename: factory-ai-readiness-reports-api-openapi.yml
  format: yaml
  label: Factory Readiness Reports API
  slug: factory-ai-readiness-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-readiness-reports-api-openapi.yml
- filename: factory-ai-service-accounts-api-openapi.yml
  format: yaml
  label: Factory Service Accounts API
  slug: factory-ai-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-service-accounts-api-openapi.yml
- filename: factory-ai-sessions-api-openapi.yml
  format: yaml
  label: Factory Sessions API
  slug: factory-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-sessions-api-openapi.yml
- filename: factory-ai-wiki-api-openapi.yml
  format: yaml
  label: Factory Wiki API
  slug: factory-ai-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factory-ai/openapi/factory-ai-wiki-api-openapi.yml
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
  domain: factory.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 28 01:24:34 2027 GMT
  host: factory.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 18:44:52 2027 GMT
  host: app.factory.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 02:46:17 2027 GMT
  host: api.factory.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Factory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Factory, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Factory
provider_slug: factory-ai
slug: factory-ai-domain-security
source_filename: factory-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: factory.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 01:24:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.factory.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 18:44:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.factory.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 02:46:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: factory.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/factory-ai/security/factory-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Autonomous
- Developer Tools
- Software Engineering
- Code Generation
- DevOps
---
