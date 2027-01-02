---
api_specs:
- filename: alignlabs-dev-accounts-api-api-openapi.yml
  format: yaml
  label: Align Accounts API
  slug: alignlabs-dev-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-accounts-api-api-openapi.yml
- filename: alignlabs-dev-cross-chain-transfers-api-api-openapi.yml
  format: yaml
  label: Align Cross Chain Transfers API
  slug: alignlabs-dev-cross-chain-transfers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-cross-chain-transfers-api-api-openapi.yml
- filename: alignlabs-dev-customers-api-api-openapi.yml
  format: yaml
  label: Align Customers API
  slug: alignlabs-dev-customers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-customers-api-api-openapi.yml
- filename: alignlabs-dev-developer-api-api-openapi.yml
  format: yaml
  label: Align Developer API
  slug: alignlabs-dev-developer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-developer-api-api-openapi.yml
- filename: alignlabs-dev-eligibility-api-openapi.yml
  format: yaml
  label: Align Eligibility API
  slug: alignlabs-dev-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-eligibility-api-openapi.yml
- filename: alignlabs-dev-external-accounts-api-api-openapi.yml
  format: yaml
  label: Align External Accounts API
  slug: alignlabs-dev-external-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-external-accounts-api-api-openapi.yml
- filename: alignlabs-dev-files-api-api-openapi.yml
  format: yaml
  label: Align Files API
  slug: alignlabs-dev-files-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-files-api-api-openapi.yml
- filename: alignlabs-dev-offramp-api-api-openapi.yml
  format: yaml
  label: Align Offramp API
  slug: alignlabs-dev-offramp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-offramp-api-api-openapi.yml
- filename: alignlabs-dev-onramp-api-api-openapi.yml
  format: yaml
  label: Align Onramp API
  slug: alignlabs-dev-onramp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-onramp-api-api-openapi.yml
- filename: alignlabs-dev-stablecoin-cost-index-api-openapi.yml
  format: yaml
  label: Align Stablecoin Cost Index API
  slug: alignlabs-dev-stablecoin-cost-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-stablecoin-cost-index-api-openapi.yml
- filename: alignlabs-dev-stablecoin-fees-api-openapi.yml
  format: yaml
  label: Align Stablecoin Fees API
  slug: alignlabs-dev-stablecoin-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-stablecoin-fees-api-openapi.yml
- filename: alignlabs-dev-virtual-accounts-api-api-openapi.yml
  format: yaml
  label: Align Virtual Accounts API
  slug: alignlabs-dev-virtual-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-virtual-accounts-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alignlabs.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 10:18:11 2027 GMT
  host: alignlabs.dev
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
name: Align Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Align, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Align
provider_slug: alignlabs-dev
slug: alignlabs-dev-domain-security
source_filename: alignlabs-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alignlabs.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 10:18:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: alignlabs.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alignlabs-dev/security/alignlabs-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Stablecoins
- Cross-Border Payments
- Virtual Accounts
- On-Ramp
- Off-Ramp
- Fintech
- MCP
---
