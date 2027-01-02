---
api_specs:
- filename: reasonblocks-billing-api-openapi.yml
  format: yaml
  label: ReasonBlocks Billing API
  slug: reasonblocks-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reasonblocks/openapi/reasonblocks-billing-api-openapi.yml
- filename: reasonblocks-codebase-findings-api-openapi.yml
  format: yaml
  label: ReasonBlocks Codebase Findings API
  slug: reasonblocks-codebase-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reasonblocks/openapi/reasonblocks-codebase-findings-api-openapi.yml
- filename: reasonblocks-health-api-openapi.yml
  format: yaml
  label: ReasonBlocks Health API
  slug: reasonblocks-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reasonblocks/openapi/reasonblocks-health-api-openapi.yml
- filename: reasonblocks-monitor-api-openapi.yml
  format: yaml
  label: ReasonBlocks Monitor API
  slug: reasonblocks-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reasonblocks/openapi/reasonblocks-monitor-api-openapi.yml
- filename: reasonblocks-monitor-telemetry-api-openapi.yml
  format: yaml
  label: ReasonBlocks Monitor Telemetry API
  slug: reasonblocks-monitor-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reasonblocks/openapi/reasonblocks-monitor-telemetry-api-openapi.yml
- filename: reasonblocks-monitors-api-openapi.yml
  format: yaml
  label: ReasonBlocks Monitors API
  slug: reasonblocks-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reasonblocks/openapi/reasonblocks-monitors-api-openapi.yml
- filename: reasonblocks-pattern-library-api-openapi.yml
  format: yaml
  label: ReasonBlocks Pattern Library API
  slug: reasonblocks-pattern-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reasonblocks/openapi/reasonblocks-pattern-library-api-openapi.yml
- filename: reasonblocks-patterns-traces-api-openapi.yml
  format: yaml
  label: ReasonBlocks Patterns & Traces API
  slug: reasonblocks-patterns-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reasonblocks/openapi/reasonblocks-patterns-traces-api-openapi.yml
- filename: reasonblocks-scoring-api-openapi.yml
  format: yaml
  label: ReasonBlocks Scoring API
  slug: reasonblocks-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reasonblocks/openapi/reasonblocks-scoring-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - reasonblocks-website.onrender.com.
  - gcp-us-west1-1.origin.onrender.com.
  - gcp-us-west1-1.origin.onrender.com.cdn.cloudflare.net.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: reasonblocks.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 05:24:11 2027 GMT
  host: reasonblocks.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:49:57 2027 GMT
  host: docs.reasonblocks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 08:57:06 2027 GMT
  host: rb-api.reasonblocks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ReasonBlocks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReasonBlocks, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ReasonBlocks
provider_slug: reasonblocks
slug: reasonblocks-domain-security
source_filename: reasonblocks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reasonblocks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 05:24:11 2027 GMT\n  hsts: false\n- host: docs.reasonblocks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:49:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: rb-api.reasonblocks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 08:57:06 2027 GMT\n  hsts: null\ndomains:\n- domain: reasonblocks.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - reasonblocks-website.onrender.com.\n  - gcp-us-west1-1.origin.onrender.com.\n  - gcp-us-west1-1.origin.onrender.com.cdn.cloudflare.net.\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reasonblocks/security/reasonblocks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Agents
- Agent Observability
- LLM
- Developer Tools
- Token Optimization
- Agent Steering
- Machine Learning
- Artificial Intelligence
- SDK
---
