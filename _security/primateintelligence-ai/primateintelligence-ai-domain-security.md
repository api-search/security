---
api_specs:
- filename: primateintelligence-ai-analyses-api-openapi.yml
  format: yaml
  label: Primate Intelligence Analyses API
  slug: primateintelligence-ai-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primateintelligence-ai/openapi/primateintelligence-ai-analyses-api-openapi.yml
- filename: primateintelligence-ai-billing-api-openapi.yml
  format: yaml
  label: Primate Intelligence Billing API
  slug: primateintelligence-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primateintelligence-ai/openapi/primateintelligence-ai-billing-api-openapi.yml
- filename: primateintelligence-ai-client-tokens-api-openapi.yml
  format: yaml
  label: Primate Intelligence Client Tokens API
  slug: primateintelligence-ai-client-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primateintelligence-ai/openapi/primateintelligence-ai-client-tokens-api-openapi.yml
- filename: primateintelligence-ai-meta-api-openapi.yml
  format: yaml
  label: Primate Intelligence Meta API
  slug: primateintelligence-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primateintelligence-ai/openapi/primateintelligence-ai-meta-api-openapi.yml
- filename: primateintelligence-ai-provisioning-api-openapi.yml
  format: yaml
  label: Primate Intelligence Provisioning API
  slug: primateintelligence-ai-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primateintelligence-ai/openapi/primateintelligence-ai-provisioning-api-openapi.yml
- filename: primateintelligence-ai-streams-api-openapi.yml
  format: yaml
  label: Primate Intelligence Streams API
  slug: primateintelligence-ai-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primateintelligence-ai/openapi/primateintelligence-ai-streams-api-openapi.yml
- filename: primateintelligence-ai-usage-api-openapi.yml
  format: yaml
  label: Primate Intelligence Usage API
  slug: primateintelligence-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primateintelligence-ai/openapi/primateintelligence-ai-usage-api-openapi.yml
- filename: primateintelligence-ai-videos-api-openapi.yml
  format: yaml
  label: Primate Intelligence Videos API
  slug: primateintelligence-ai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primateintelligence-ai/openapi/primateintelligence-ai-videos-api-openapi.yml
- filename: primateintelligence-ai-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Primate Intelligence Webhook Endpoints API
  slug: primateintelligence-ai-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primateintelligence-ai/openapi/primateintelligence-ai-webhook-endpoints-api-openapi.yml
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
  domain: primateintelligence.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 04:53:06 2027 GMT
  host: primateintelligence.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 19:32:24 2027 GMT
  host: api.primateintelligence.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 18:25:45 2027 GMT
  host: dev-api.primateintelligence.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Primate Intelligence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Primate Intelligence, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Primate Intelligence
provider_slug: primateintelligence-ai
slug: primateintelligence-ai-domain-security
source_filename: primateintelligence-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: primateintelligence.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 04:53:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.primateintelligence.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:32:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev-api.primateintelligence.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 18:25:45 2027 GMT\n  hsts: null\ndomains:\n- domain: primateintelligence.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/primateintelligence-ai/security/primateintelligence-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video
- Real-Time
- JEPA
- Platform
---
