---
api_specs:
- filename: popp-agents-api-openapi.yml
  format: yaml
  label: Popp Agents API
  slug: popp-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-agents-api-openapi.yml
- filename: popp-analysis-api-openapi.yml
  format: yaml
  label: Popp Analysis API
  slug: popp-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-analysis-api-openapi.yml
- filename: popp-ats-api-openapi.yml
  format: yaml
  label: Popp ATS API
  slug: popp-ats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-ats-api-openapi.yml
- filename: popp-campaigns-api-openapi.yml
  format: yaml
  label: Popp Campaigns API
  slug: popp-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-campaigns-api-openapi.yml
- filename: popp-candidate-lists-api-openapi.yml
  format: yaml
  label: Popp Candidate Lists API
  slug: popp-candidate-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-candidate-lists-api-openapi.yml
- filename: popp-candidates-api-openapi.yml
  format: yaml
  label: Popp Candidates API
  slug: popp-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-candidates-api-openapi.yml
- filename: popp-conversations-api-openapi.yml
  format: yaml
  label: Popp Conversations API
  slug: popp-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-conversations-api-openapi.yml
- filename: popp-custom-fields-beta-api-openapi.yml
  format: yaml
  label: Popp Custom Fields (Beta) API
  slug: popp-custom-fields-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-custom-fields-beta-api-openapi.yml
- filename: popp-document-credentials-api-openapi.yml
  format: yaml
  label: Popp Document Credentials API
  slug: popp-document-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-document-credentials-api-openapi.yml
- filename: popp-documents-api-openapi.yml
  format: yaml
  label: Popp Documents API
  slug: popp-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-documents-api-openapi.yml
- filename: popp-organization-configuration-api-openapi.yml
  format: yaml
  label: Popp Organization Configuration API
  slug: popp-organization-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-organization-configuration-api-openapi.yml
- filename: popp-organizations-api-openapi.yml
  format: yaml
  label: Popp Organizations API
  slug: popp-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-organizations-api-openapi.yml
- filename: popp-scheduling-api-openapi.yml
  format: yaml
  label: Popp Scheduling API
  slug: popp-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-scheduling-api-openapi.yml
- filename: popp-tags-api-openapi.yml
  format: yaml
  label: Popp Tags API
  slug: popp-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-tags-api-openapi.yml
- filename: popp-templates-api-openapi.yml
  format: yaml
  label: Popp Templates API
  slug: popp-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-templates-api-openapi.yml
- filename: popp-users-api-openapi.yml
  format: yaml
  label: Popp Users API
  slug: popp-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-users-api-openapi.yml
- filename: popp-webhooks-api-openapi.yml
  format: yaml
  label: Popp Webhooks API
  slug: popp-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-webhooks-api-openapi.yml
- filename: popp-workflows-api-openapi.yml
  format: yaml
  label: Popp Workflows API
  slug: popp-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popp/openapi/popp-workflows-api-openapi.yml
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
  domain: joinpopp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 11:00:21 2027 GMT
  host: joinpopp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: api.joinpopp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Popp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Popp, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Popp
provider_slug: popp
slug: popp-domain-security
source_filename: popp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: joinpopp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:00:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.joinpopp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: joinpopp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/popp/security/popp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Recruiting
- Staffing
- Hiring
- Conversational AI
- Automation
- Scheduling
- Workflows
- Webhook
- MCP
- Agents
---
