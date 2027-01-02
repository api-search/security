---
api_specs:
- filename: chainaware-ai-behaviour-prediction-api-api-openapi.yml
  format: yaml
  label: ChainAware.ai Behaviour Prediction API
  slug: chainaware-ai-behaviour-prediction-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainaware-ai/openapi/chainaware-ai-behaviour-prediction-api-api-openapi.yml
- filename: chainaware-ai-credit-score-api-api-openapi.yml
  format: yaml
  label: ChainAware.ai Credit Score API
  slug: chainaware-ai-credit-score-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainaware-ai/openapi/chainaware-ai-credit-score-api-api-openapi.yml
- filename: chainaware-ai-fraud-api-api-openapi.yml
  format: yaml
  label: ChainAware.ai Fraud API
  slug: chainaware-ai-fraud-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainaware-ai/openapi/chainaware-ai-fraud-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: chainaware.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 20 07:44:28 2027 GMT
  host: chainaware.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 07:12:00 2027 GMT
  host: prediction.mcp.chainaware.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 07:52:12 2027 GMT
  host: api.chainaware.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ChainAware.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChainAware.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ChainAware.ai
provider_slug: chainaware-ai
slug: chainaware-ai-domain-security
source_filename: chainaware-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chainaware.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 07:44:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: prediction.mcp.chainaware.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 07:12:00 2027 GMT\n  hsts: false\n- host: api.chainaware.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 07:52:12 2027 GMT\n  hsts: null\ndomains:\n- domain: chainaware.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chainaware-ai/security/chainaware-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Web3
- DeFi
- Fraud Prevention
- AML
- Compliance
- Credit Scoring
- Risk Scoring
- Smart Contract Security
- Agent Trust
- MCP
- A2A
- x402
- Agents
- Agent-Native
- Estonia
---
