---
api_specs:
- filename: hyperresearch-ai-account-api-openapi.yml
  format: yaml
  label: Hyperresearch Account API
  slug: hyperresearch-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-account-api-openapi.yml
- filename: hyperresearch-ai-agent-connections-api-openapi.yml
  format: yaml
  label: Hyperresearch agent connections API
  slug: hyperresearch-ai-agent-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-agent-connections-api-openapi.yml
- filename: hyperresearch-ai-answers-api-openapi.yml
  format: yaml
  label: Hyperresearch Answers API
  slug: hyperresearch-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-answers-api-openapi.yml
- filename: hyperresearch-ai-auth-api-openapi.yml
  format: yaml
  label: Hyperresearch Auth API
  slug: hyperresearch-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-auth-api-openapi.yml
- filename: hyperresearch-ai-billing-api-openapi.yml
  format: yaml
  label: Hyperresearch Billing API
  slug: hyperresearch-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-billing-api-openapi.yml
- filename: hyperresearch-ai-demo-api-openapi.yml
  format: yaml
  label: Hyperresearch Demo API
  slug: hyperresearch-ai-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-demo-api-openapi.yml
- filename: hyperresearch-ai-keys-api-openapi.yml
  format: yaml
  label: Hyperresearch Keys API
  slug: hyperresearch-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-keys-api-openapi.yml
- filename: hyperresearch-ai-meta-api-openapi.yml
  format: yaml
  label: Hyperresearch Meta API
  slug: hyperresearch-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-meta-api-openapi.yml
- filename: hyperresearch-ai-projects-api-openapi.yml
  format: yaml
  label: Hyperresearch Projects API
  slug: hyperresearch-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-projects-api-openapi.yml
- filename: hyperresearch-ai-runs-api-openapi.yml
  format: yaml
  label: Hyperresearch Runs API
  slug: hyperresearch-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-runs-api-openapi.yml
- filename: hyperresearch-ai-scholar-api-openapi.yml
  format: yaml
  label: Hyperresearch Scholar API
  slug: hyperresearch-ai-scholar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-scholar-api-openapi.yml
- filename: hyperresearch-ai-usage-api-openapi.yml
  format: yaml
  label: Hyperresearch Usage API
  slug: hyperresearch-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-usage-api-openapi.yml
- filename: hyperresearch-ai-vault-api-openapi.yml
  format: yaml
  label: Hyperresearch Vault API
  slug: hyperresearch-ai-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-vault-api-openapi.yml
- filename: hyperresearch-ai-verify-api-openapi.yml
  format: yaml
  label: Hyperresearch Verify API
  slug: hyperresearch-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-verify-api-openapi.yml
- filename: hyperresearch-ai-webhooks-api-openapi.yml
  format: yaml
  label: Hyperresearch Webhooks API
  slug: hyperresearch-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-webhooks-api-openapi.yml
- filename: hyperresearch-ai-workspaces-api-openapi.yml
  format: yaml
  label: Hyperresearch Workspaces API
  slug: hyperresearch-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hyperresearch.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 15:03:44 2027 GMT
  host: hyperresearch.ai
  hsts: false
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
- cert_expires: Feb 11 06:28:08 2027 GMT
  host: api.hyperresearch.ai
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hyperresearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hyperresearch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hyperresearch
provider_slug: hyperresearch-ai
slug: hyperresearch-ai-domain-security
source_filename: hyperresearch-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hyperresearch.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:03:44 2027 GMT\n  hsts: false\n- host: api.hyperresearch.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 06:28:08 2027 GMT\n  hsts: null\ndomains:\n- domain: hyperresearch.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperresearch-ai/security/hyperresearch-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Search
- Research
- Data
---
