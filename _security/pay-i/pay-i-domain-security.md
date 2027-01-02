---
api_specs:
- filename: pay-i-anthropic-requests-api-openapi.yml
  format: yaml
  label: Pay-i Anthropic Requests API
  slug: pay-i-anthropic-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-anthropic-requests-api-openapi.yml
- filename: pay-i-aws-bedrock-requests-api-openapi.yml
  format: yaml
  label: Pay-i AWS Bedrock Requests API
  slug: pay-i-aws-bedrock-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-aws-bedrock-requests-api-openapi.yml
- filename: pay-i-azure-anthropic-requests-api-openapi.yml
  format: yaml
  label: Pay-i Azure Anthropic Requests API
  slug: pay-i-azure-anthropic-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-azure-anthropic-requests-api-openapi.yml
- filename: pay-i-azure-openai-requests-api-openapi.yml
  format: yaml
  label: Pay-i Azure OpenAI Requests API
  slug: pay-i-azure-openai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-azure-openai-requests-api-openapi.yml
- filename: pay-i-categories-api-openapi.yml
  format: yaml
  label: Pay-i Categories API
  slug: pay-i-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-categories-api-openapi.yml
- filename: pay-i-google-vertex-requests-api-openapi.yml
  format: yaml
  label: Pay-i Google Vertex Requests API
  slug: pay-i-google-vertex-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-google-vertex-requests-api-openapi.yml
- filename: pay-i-ingest-events-api-openapi.yml
  format: yaml
  label: Pay-i Ingest Events API
  slug: pay-i-ingest-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-ingest-events-api-openapi.yml
- filename: pay-i-kpis-api-openapi.yml
  format: yaml
  label: Pay-i KP Is API
  slug: pay-i-kpis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-kpis-api-openapi.yml
- filename: pay-i-limits-api-openapi.yml
  format: yaml
  label: Pay-i Limits API
  slug: pay-i-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-limits-api-openapi.yml
- filename: pay-i-openai-requests-api-openapi.yml
  format: yaml
  label: Pay-i OpenAI Requests API
  slug: pay-i-openai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-openai-requests-api-openapi.yml
- filename: pay-i-reports-api-openapi.yml
  format: yaml
  label: Pay-i Reports API
  slug: pay-i-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-reports-api-openapi.yml
- filename: pay-i-requests-api-openapi.yml
  format: yaml
  label: Pay-i Requests API
  slug: pay-i-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-requests-api-openapi.yml
- filename: pay-i-resources-api-openapi.yml
  format: yaml
  label: Pay-i Resources API
  slug: pay-i-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-resources-api-openapi.yml
- filename: pay-i-use-cases-api-openapi.yml
  format: yaml
  label: Pay-i Use Cases API
  slug: pay-i-use-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pay-i/openapi/pay-i-use-cases-api-openapi.yml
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
  domain: pay-i.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 21 23:31:44 2027 GMT
  host: www.pay-i.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 23:31:44 2027 GMT
  host: docs.pay-i.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 21:59:26 2027 GMT
  host: api.pay-i.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pay-i Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pay-i, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pay-i
provider_slug: pay-i
slug: pay-i-domain-security
source_filename: pay-i-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pay-i.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:31:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.pay-i.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:31:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pay-i.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 21:59:26 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: pay-i.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pay-i/security/pay-i-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- FinOps
- Observability
- Cost Management
- Generative AI
- LLM
- Analytics
- Governance
- Metering
---
