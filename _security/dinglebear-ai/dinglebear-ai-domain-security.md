---
api_specs:
- filename: dinglebear-ai-admin-api-openapi.yml
  format: yaml
  label: dingleBEAR Admin API
  slug: dinglebear-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-admin-api-openapi.yml
- filename: dinglebear-ai-artifacts-api-openapi.yml
  format: yaml
  label: dingleBEAR Artifacts API
  slug: dinglebear-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-artifacts-api-openapi.yml
- filename: dinglebear-ai-codex-control-api-openapi.yml
  format: yaml
  label: dingleBEAR Codex Control API
  slug: dinglebear-ai-codex-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-codex-control-api-openapi.yml
- filename: dinglebear-ai-discovery-api-openapi.yml
  format: yaml
  label: dingleBEAR Discovery API
  slug: dinglebear-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-discovery-api-openapi.yml
- filename: dinglebear-ai-exploration-api-openapi.yml
  format: yaml
  label: dingleBEAR Exploration API
  slug: dinglebear-ai-exploration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-exploration-api-openapi.yml
- filename: dinglebear-ai-graph-api-openapi.yml
  format: yaml
  label: dingleBEAR Graph API
  slug: dinglebear-ai-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-graph-api-openapi.yml
- filename: dinglebear-ai-jobs-api-openapi.yml
  format: yaml
  label: dingleBEAR Jobs API
  slug: dinglebear-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-jobs-api-openapi.yml
- filename: dinglebear-ai-memory-api-openapi.yml
  format: yaml
  label: dingleBEAR Memory API
  slug: dinglebear-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-memory-api-openapi.yml
- filename: dinglebear-ai-mobile-api-openapi.yml
  format: yaml
  label: dingleBEAR Mobile API
  slug: dinglebear-ai-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-mobile-api-openapi.yml
- filename: dinglebear-ai-projections-api-openapi.yml
  format: yaml
  label: dingleBEAR Projections API
  slug: dinglebear-ai-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-projections-api-openapi.yml
- filename: dinglebear-ai-providers-api-openapi.yml
  format: yaml
  label: dingleBEAR Providers API
  slug: dinglebear-ai-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-providers-api-openapi.yml
- filename: dinglebear-ai-rag-api-openapi.yml
  format: yaml
  label: dingleBEAR Rag API
  slug: dinglebear-ai-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-rag-api-openapi.yml
- filename: dinglebear-ai-sources-api-openapi.yml
  format: yaml
  label: dingleBEAR Sources API
  slug: dinglebear-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-sources-api-openapi.yml
- filename: dinglebear-ai-system-api-openapi.yml
  format: yaml
  label: dingleBEAR System API
  slug: dinglebear-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-system-api-openapi.yml
- filename: dinglebear-ai-uploads-api-openapi.yml
  format: yaml
  label: dingleBEAR Uploads API
  slug: dinglebear-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-uploads-api-openapi.yml
- filename: dinglebear-ai-watch-api-openapi.yml
  format: yaml
  label: dingleBEAR Watch API
  slug: dinglebear-ai-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-watch-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dinglebear.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: dinglebear.ai
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: dingleBEAR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dingleBEAR, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: dingleBEAR
provider_slug: dinglebear-ai
slug: dinglebear-ai-domain-security
source_filename: dinglebear-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dinglebear.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: dinglebear.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dinglebear-ai/security/dinglebear-ai-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- MCP
- Model Context Protocol
- Notifications
- Apprise
- Rust
- CLI
- Homelab
- Open Source
---
