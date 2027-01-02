---
api_specs:
- filename: athaus-ai-public-api-openapi.yml
  format: yaml
  label: Athaus Public API
  slug: athaus-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-public-api-openapi.yml
- filename: athaus-ai-api-keys-api-openapi.yml
  format: yaml
  label: Athaus API Keys API
  slug: athaus-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-api-keys-api-openapi.yml
- filename: athaus-ai-automations-api-openapi.yml
  format: yaml
  label: Athaus Automations API
  slug: athaus-ai-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-automations-api-openapi.yml
- filename: athaus-ai-contacts-api-openapi.yml
  format: yaml
  label: Athaus Contacts API
  slug: athaus-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-contacts-api-openapi.yml
- filename: athaus-ai-events-api-openapi.yml
  format: yaml
  label: Athaus Events API
  slug: athaus-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-events-api-openapi.yml
- filename: athaus-ai-files-api-openapi.yml
  format: yaml
  label: Athaus Files API
  slug: athaus-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-files-api-openapi.yml
- filename: athaus-ai-inquiries-api-openapi.yml
  format: yaml
  label: Athaus Inquiries API
  slug: athaus-ai-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-inquiries-api-openapi.yml
- filename: athaus-ai-listings-api-openapi.yml
  format: yaml
  label: Athaus Listings API
  slug: athaus-ai-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-listings-api-openapi.yml
- filename: athaus-ai-me-api-openapi.yml
  format: yaml
  label: Athaus Me API
  slug: athaus-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-me-api-openapi.yml
- filename: athaus-ai-projects-api-openapi.yml
  format: yaml
  label: Athaus Projects API
  slug: athaus-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-projects-api-openapi.yml
- filename: athaus-ai-proposals-api-openapi.yml
  format: yaml
  label: Athaus Proposals API
  slug: athaus-ai-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-proposals-api-openapi.yml
- filename: athaus-ai-test-mode-api-openapi.yml
  format: yaml
  label: Athaus Test mode API
  slug: athaus-ai-test-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-test-mode-api-openapi.yml
- filename: athaus-ai-viewings-api-openapi.yml
  format: yaml
  label: Athaus Viewings API
  slug: athaus-ai-viewings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-viewings-api-openapi.yml
- filename: athaus-ai-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Athaus Webhook Endpoints API
  slug: athaus-ai-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-webhook-endpoints-api-openapi.yml
- filename: athaus-ai-webhooks-api-openapi.yml
  format: yaml
  label: Athaus Webhooks API
  slug: athaus-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: athaus.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 00:09:48 2027 GMT
  host: athaus.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Athaus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Athaus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Athaus
provider_slug: athaus-ai
slug: athaus-ai-domain-security
source_filename: athaus-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: athaus.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 00:09:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: athaus.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/athaus-ai/security/athaus-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Property Search
- Germany
- MCP
- AI Agents
- Listings
- Webhook
- Company
---
