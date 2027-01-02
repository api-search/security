---
api_specs:
- filename: blockgenomics-io-agents-api-openapi.yml
  format: yaml
  label: Block Genomics Agents API
  slug: blockgenomics-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-agents-api-openapi.yml
- filename: blockgenomics-io-auth-api-openapi.yml
  format: yaml
  label: Block Genomics Auth API
  slug: blockgenomics-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-auth-api-openapi.yml
- filename: blockgenomics-io-block-api-openapi.yml
  format: yaml
  label: Block Genomics Block API
  slug: blockgenomics-io-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-block-api-openapi.yml
- filename: blockgenomics-io-discovery-api-openapi.yml
  format: yaml
  label: Block Genomics Discovery API
  slug: blockgenomics-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-discovery-api-openapi.yml
- filename: blockgenomics-io-experiences-api-openapi.yml
  format: yaml
  label: Block Genomics Experiences API
  slug: blockgenomics-io-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-experiences-api-openapi.yml
- filename: blockgenomics-io-identity-api-openapi.yml
  format: yaml
  label: Block Genomics Identity API
  slug: blockgenomics-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-identity-api-openapi.yml
- filename: blockgenomics-io-sandbox-api-openapi.yml
  format: yaml
  label: Block Genomics Sandbox API
  slug: blockgenomics-io-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-sandbox-api-openapi.yml
- filename: blockgenomics-io-world-api-openapi.yml
  format: yaml
  label: Block Genomics World API
  slug: blockgenomics-io-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-world-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blockgenomics.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 18 06:49:04 2027 GMT
  host: blockgenomics.io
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
name: Block Genomics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Block Genomics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Block Genomics
provider_slug: blockgenomics-io
slug: blockgenomics-io-domain-security
source_filename: blockgenomics-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blockgenomics.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 06:49:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: blockgenomics.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blockgenomics-io/security/blockgenomics-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Bitcoin
- Ordinals
- AI Agents
- Identity
- MCP
- Blockchain
- Agent Identity
---
