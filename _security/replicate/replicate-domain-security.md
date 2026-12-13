---
api_specs:
- filename: replicate-accounts-api-openapi.yml
  format: yaml
  label: Replicate Accounts API
  slug: replicate-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-accounts-api-openapi.yml
- filename: replicate-cancel-api-openapi.yml
  format: yaml
  label: Replicate Cancel API
  slug: replicate-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-cancel-api-openapi.yml
- filename: replicate-collections-api-openapi.yml
  format: yaml
  label: Replicate Collections API
  slug: replicate-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-collections-api-openapi.yml
- filename: replicate-deployments-api-openapi.yml
  format: yaml
  label: Replicate Deployments API
  slug: replicate-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-deployments-api-openapi.yml
- filename: replicate-hardware-api-openapi.yml
  format: yaml
  label: Replicate Hardware API
  slug: replicate-hardware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-hardware-api-openapi.yml
- filename: replicate-model-api-openapi.yml
  format: yaml
  label: Replicate Model API
  slug: replicate-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-model-api-openapi.yml
- filename: replicate-models-api-openapi.yml
  format: yaml
  label: Replicate Models API
  slug: replicate-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-models-api-openapi.yml
- filename: replicate-predictions-api-openapi.yml
  format: yaml
  label: Replicate Predictions API
  slug: replicate-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-predictions-api-openapi.yml
- filename: replicate-secrets-api-openapi.yml
  format: yaml
  label: Replicate Secrets API
  slug: replicate-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-secrets-api-openapi.yml
- filename: replicate-training-api-openapi.yml
  format: yaml
  label: Replicate Training API
  slug: replicate-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-training-api-openapi.yml
- filename: replicate-trainings-api-openapi.yml
  format: yaml
  label: Replicate Trainings API
  slug: replicate-trainings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-trainings-api-openapi.yml
- filename: replicate-account-api-openapi.yml
  format: yaml
  label: Replicate Account API
  slug: replicate-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-account-api-openapi.yml
- filename: replicate-files-api-openapi.yml
  format: yaml
  label: Replicate Files API
  slug: replicate-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-files-api-openapi.yml
- filename: replicate-search-api-openapi.yml
  format: yaml
  label: Replicate Search API
  slug: replicate-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-search-api-openapi.yml
- filename: replicate-webhooks-api-openapi.yml
  format: yaml
  label: Replicate Webhooks API
  slug: replicate-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicate/openapi/replicate-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: replicate.com
  spf: true
hosts:
- cert_expires: Feb  8 21:55:07 2027 GMT
  host: replicate.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 14 22:51:27 2027 GMT
  host: api.replicate.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Replicate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Replicate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Replicate
provider_slug: replicate
slug: replicate-domain-security
source_filename: replicate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: replicate.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:55:07 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.replicate.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:51:27 2027 GMT\n  hsts: null\ndomains:\n- domain: replicate.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/replicate/security/replicate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Machine Learning
- Image Generation
- Language Models
- Model Deployment
- Inference
---
