---
api_specs:
- filename: january-ai-authentication-api-openapi.yml
  format: yaml
  label: January AI Authentication API
  slug: january-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-authentication-api-openapi.yml
- filename: january-ai-credits-api-openapi.yml
  format: yaml
  label: January AI Credits API
  slug: january-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-credits-api-openapi.yml
- filename: january-ai-extractions-api-openapi.yml
  format: yaml
  label: January AI Extractions API
  slug: january-ai-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-extractions-api-openapi.yml
- filename: january-ai-food-analysis-api-openapi.yml
  format: yaml
  label: January AI Food Analysis API
  slug: january-ai-food-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-food-analysis-api-openapi.yml
- filename: january-ai-food-logs-api-openapi.yml
  format: yaml
  label: January AI Food Logs API
  slug: january-ai-food-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-food-logs-api-openapi.yml
- filename: january-ai-foods-api-openapi.yml
  format: yaml
  label: January AI Foods API
  slug: january-ai-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-foods-api-openapi.yml
- filename: january-ai-glucose-api-openapi.yml
  format: yaml
  label: January AI Glucose API
  slug: january-ai-glucose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-glucose-api-openapi.yml
- filename: january-ai-literature-api-openapi.yml
  format: yaml
  label: January AI Literature API
  slug: january-ai-literature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-literature-api-openapi.yml
- filename: january-ai-patients-api-openapi.yml
  format: yaml
  label: January AI Patients API
  slug: january-ai-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-patients-api-openapi.yml
- filename: january-ai-restaurants-api-openapi.yml
  format: yaml
  label: January AI Restaurants API
  slug: january-ai-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-restaurants-api-openapi.yml
- filename: january-ai-water-logs-api-openapi.yml
  format: yaml
  label: January AI Water Logs API
  slug: january-ai-water-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-water-logs-api-openapi.yml
- filename: january-ai-weight-logs-api-openapi.yml
  format: yaml
  label: January AI Weight Logs API
  slug: january-ai-weight-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-weight-logs-api-openapi.yml
- filename: january-ai-chat-completions-api-openapi.yml
  format: yaml
  label: January AI Chat Completions API
  slug: january-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: january.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 02:17:44 2027 GMT
  host: january.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: January AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for January AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: January AI
provider_slug: january-ai
slug: january-ai-domain-security
source_filename: january-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: january.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 02:17:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: january.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/january-ai/security/january-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Artificial Intelligence
- Data
---
