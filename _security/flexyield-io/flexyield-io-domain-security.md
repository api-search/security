---
api_specs:
- filename: flexyield-io-agents-api-openapi.yml
  format: yaml
  label: flexyield-io Agents API
  slug: flexyield-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexyield-io/openapi/flexyield-io-agents-api-openapi.yml
- filename: flexyield-io-data-api-openapi.yml
  format: yaml
  label: flexyield-io Data API
  slug: flexyield-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexyield-io/openapi/flexyield-io-data-api-openapi.yml
- filename: flexyield-io-keys-api-openapi.yml
  format: yaml
  label: flexyield-io Keys API
  slug: flexyield-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexyield-io/openapi/flexyield-io-keys-api-openapi.yml
- filename: flexyield-io-rpc-api-openapi.yml
  format: yaml
  label: flexyield-io Rpc API
  slug: flexyield-io-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexyield-io/openapi/flexyield-io-rpc-api-openapi.yml
- filename: flexyield-io-statements-api-openapi.yml
  format: yaml
  label: flexyield-io Statements API
  slug: flexyield-io-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexyield-io/openapi/flexyield-io-statements-api-openapi.yml
- filename: flexyield-io-toolbox-api-openapi.yml
  format: yaml
  label: flexyield-io Toolbox API
  slug: flexyield-io-toolbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexyield-io/openapi/flexyield-io-toolbox-api-openapi.yml
- filename: flexyield-io-x402-api-openapi.yml
  format: yaml
  label: flexyield-io X402 API
  slug: flexyield-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexyield-io/openapi/flexyield-io-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flexyield.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 09:58:13 2027 GMT
  host: flexyield.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: flexyield-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for flexyield-io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: flexyield-io
provider_slug: flexyield-io
slug: flexyield-io-domain-security
source_filename: flexyield-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flexyield.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 09:58:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flexyield.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flexyield-io/security/flexyield-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- API Gateway
- Unified Billing
- Multi-Chain
- Free Tier
---
