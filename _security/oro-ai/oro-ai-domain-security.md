---
api_specs:
- filename: oro-ai-auth-api-openapi.yml
  format: yaml
  label: ORO AI Auth API
  slug: oro-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oro-ai/openapi/oro-ai-auth-api-openapi.yml
- filename: oro-ai-health-api-openapi.yml
  format: yaml
  label: ORO AI Health API
  slug: oro-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oro-ai/openapi/oro-ai-health-api-openapi.yml
- filename: oro-ai-miner-api-openapi.yml
  format: yaml
  label: ORO AI Miner API
  slug: oro-ai-miner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oro-ai/openapi/oro-ai-miner-api-openapi.yml
- filename: oro-ai-public-api-openapi.yml
  format: yaml
  label: ORO AI Public API
  slug: oro-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oro-ai/openapi/oro-ai-public-api-openapi.yml
- filename: oro-ai-validator-api-openapi.yml
  format: yaml
  label: ORO AI Validator API
  slug: oro-ai-validator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oro-ai/openapi/oro-ai-validator-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oroagents.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: www.oroagents.com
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
name: ORO AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ORO AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ORO AI
provider_slug: oro-ai
slug: oro-ai-domain-security
source_filename: oro-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.oroagents.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: oroagents.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oro-ai/security/oro-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Benchmarks
- Evaluation
- Simulation
- Bittensor
- Research
---
