---
api_specs:
- filename: determined-ai-authentication-api-openapi.yml
  format: yaml
  label: Determined AI Authentication API
  slug: determined-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/determined-ai/openapi/determined-ai-authentication-api-openapi.yml
- filename: determined-ai-checkpoints-api-openapi.yml
  format: yaml
  label: Determined AI Checkpoints API
  slug: determined-ai-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/determined-ai/openapi/determined-ai-checkpoints-api-openapi.yml
- filename: determined-ai-cluster-api-openapi.yml
  format: yaml
  label: Determined AI Cluster API
  slug: determined-ai-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/determined-ai/openapi/determined-ai-cluster-api-openapi.yml
- filename: determined-ai-experiments-api-openapi.yml
  format: yaml
  label: Determined AI Experiments API
  slug: determined-ai-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/determined-ai/openapi/determined-ai-experiments-api-openapi.yml
- filename: determined-ai-models-api-openapi.yml
  format: yaml
  label: Determined AI Models API
  slug: determined-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/determined-ai/openapi/determined-ai-models-api-openapi.yml
- filename: determined-ai-templates-api-openapi.yml
  format: yaml
  label: Determined AI Templates API
  slug: determined-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/determined-ai/openapi/determined-ai-templates-api-openapi.yml
- filename: determined-ai-tokens-api-openapi.yml
  format: yaml
  label: Determined AI Tokens API
  slug: determined-ai-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/determined-ai/openapi/determined-ai-tokens-api-openapi.yml
- filename: determined-ai-users-api-openapi.yml
  format: yaml
  label: Determined AI Users API
  slug: determined-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/determined-ai/openapi/determined-ai-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: determined.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: www.determined.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: docs.determined.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Determined AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Determined AI, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Determined AI
provider_slug: determined-ai
slug: determined-ai-domain-security
source_filename: determined-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.determined.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: null\n- host: docs.determined.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: determined.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/determined-ai/security/determined-ai-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Artificial Intelligence
- Deep Learning
- Machine Learning
- MLOps
---
