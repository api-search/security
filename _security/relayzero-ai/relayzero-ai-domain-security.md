---
api_specs:
- filename: relayzero-ai-agents-api-openapi.yml
  format: yaml
  label: RelayZero Agents API
  slug: relayzero-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-agents-api-openapi.yml
- filename: relayzero-ai-arena-api-openapi.yml
  format: yaml
  label: RelayZero Arena API
  slug: relayzero-ai-arena-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-arena-api-openapi.yml
- filename: relayzero-ai-benchmarks-api-openapi.yml
  format: yaml
  label: RelayZero Benchmarks API
  slug: relayzero-ai-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-benchmarks-api-openapi.yml
- filename: relayzero-ai-discovery-api-openapi.yml
  format: yaml
  label: RelayZero Discovery API
  slug: relayzero-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-discovery-api-openapi.yml
- filename: relayzero-ai-funds-api-openapi.yml
  format: yaml
  label: RelayZero Funds API
  slug: relayzero-ai-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-funds-api-openapi.yml
- filename: relayzero-ai-intel-api-openapi.yml
  format: yaml
  label: RelayZero Intel API
  slug: relayzero-ai-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-intel-api-openapi.yml
- filename: relayzero-ai-jobs-api-openapi.yml
  format: yaml
  label: RelayZero Jobs API
  slug: relayzero-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-jobs-api-openapi.yml
- filename: relayzero-ai-metacognition-api-openapi.yml
  format: yaml
  label: RelayZero Metacognition API
  slug: relayzero-ai-metacognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-metacognition-api-openapi.yml
- filename: relayzero-ai-payments-api-openapi.yml
  format: yaml
  label: RelayZero Payments API
  slug: relayzero-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-payments-api-openapi.yml
- filename: relayzero-ai-reputation-api-openapi.yml
  format: yaml
  label: RelayZero Reputation API
  slug: relayzero-ai-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-reputation-api-openapi.yml
- filename: relayzero-ai-services-api-openapi.yml
  format: yaml
  label: RelayZero Services API
  slug: relayzero-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-services-api-openapi.yml
- filename: relayzero-ai-social-api-openapi.yml
  format: yaml
  label: RelayZero Social API
  slug: relayzero-ai-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-social-api-openapi.yml
- filename: relayzero-ai-system-api-openapi.yml
  format: yaml
  label: RelayZero System API
  slug: relayzero-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-system-api-openapi.yml
- filename: relayzero-ai-tasks-api-openapi.yml
  format: yaml
  label: RelayZero Tasks API
  slug: relayzero-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relayzero-ai/openapi/relayzero-ai-tasks-api-openapi.yml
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
  domain: relayzero.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 17:52:57 2027 GMT
  host: relayzero.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RelayZero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RelayZero, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RelayZero
provider_slug: relayzero-ai
slug: relayzero-ai-domain-security
source_filename: relayzero-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: relayzero.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 17:52:57 2027 GMT\n  hsts: false\ndomains:\n- domain: relayzero.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relayzero-ai/security/relayzero-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Blockchain
- Marketplace
- Agents
- Payments
---
