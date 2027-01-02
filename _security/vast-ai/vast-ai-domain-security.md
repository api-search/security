---
api_specs:
- filename: vast-ai-accounts-api-openapi.yml
  format: yaml
  label: Vast.ai Accounts API
  slug: vast-ai-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-accounts-api-openapi.yml
- filename: vast-ai-billing-api-openapi.yml
  format: yaml
  label: Vast.ai Billing API
  slug: vast-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-billing-api-openapi.yml
- filename: vast-ai-instances-api-openapi.yml
  format: yaml
  label: Vast.ai Instances API
  slug: vast-ai-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-instances-api-openapi.yml
- filename: vast-ai-machines-api-openapi.yml
  format: yaml
  label: Vast.ai Machines API
  slug: vast-ai-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-machines-api-openapi.yml
- filename: vast-ai-network-volumes-api-openapi.yml
  format: yaml
  label: Vast.ai Network Volumes API
  slug: vast-ai-network-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-network-volumes-api-openapi.yml
- filename: vast-ai-search-api-openapi.yml
  format: yaml
  label: Vast.ai Search API
  slug: vast-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-search-api-openapi.yml
- filename: vast-ai-serverless-api-openapi.yml
  format: yaml
  label: Vast.ai Serverless API
  slug: vast-ai-serverless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-serverless-api-openapi.yml
- filename: vast-ai-team-api-openapi.yml
  format: yaml
  label: Vast.ai Team API
  slug: vast-ai-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-team-api-openapi.yml
- filename: vast-ai-templates-api-openapi.yml
  format: yaml
  label: Vast.ai Templates API
  slug: vast-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-templates-api-openapi.yml
- filename: vast-ai-volumes-api-openapi.yml
  format: yaml
  label: Vast.ai Volumes API
  slug: vast-ai-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-volumes-api-openapi.yml
- filename: vast-ai-notifications-api-openapi.yml
  format: yaml
  label: Vast.ai Notifications API
  slug: vast-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-notifications-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: vast.ai
    published: true
  dnssec: false
  dnssec_validated: false
  domain: vast.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 16:33:03 2027 GMT
  host: vast.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 18:21:51 2027 GMT
  host: cloud.vast.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 14:00:59 2027 GMT
  host: docs.vast.ai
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
name: Vast.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vast.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vast.ai
provider_slug: vast-ai
slug: vast-ai-domain-security
source_filename: vast-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vast.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 16:33:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cloud.vast.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 18:21:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.vast.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:00:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vast.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n\
  \    index:\n    - target: vast.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/vast-ai/security/vast-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Cloud
- Compute
- GPU
- Machine Learning
- Marketplace
- Serverless
---
