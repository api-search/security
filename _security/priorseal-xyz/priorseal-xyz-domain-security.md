---
api_specs:
- filename: priorseal-xyz-agent-credit-packs-api-openapi.yml
  format: yaml
  label: PriorSeal Agent Credit Packs API
  slug: priorseal-xyz-agent-credit-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-agent-credit-packs-api-openapi.yml
- filename: priorseal-xyz-archive-api-openapi.yml
  format: yaml
  label: PriorSeal Archive API
  slug: priorseal-xyz-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-archive-api-openapi.yml
- filename: priorseal-xyz-authorizations-api-openapi.yml
  format: yaml
  label: PriorSeal Authorizations API
  slug: priorseal-xyz-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-authorizations-api-openapi.yml
- filename: priorseal-xyz-capabilities-api-openapi.yml
  format: yaml
  label: PriorSeal Capabilities API
  slug: priorseal-xyz-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-capabilities-api-openapi.yml
- filename: priorseal-xyz-evidence-api-openapi.yml
  format: yaml
  label: PriorSeal Evidence API
  slug: priorseal-xyz-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-evidence-api-openapi.yml
- filename: priorseal-xyz-executions-api-openapi.yml
  format: yaml
  label: PriorSeal Executions API
  slug: priorseal-xyz-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-executions-api-openapi.yml
- filename: priorseal-xyz-health-api-openapi.yml
  format: yaml
  label: PriorSeal Health API
  slug: priorseal-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-health-api-openapi.yml
- filename: priorseal-xyz-integration-readiness-api-openapi.yml
  format: yaml
  label: PriorSeal Integration Readiness API
  slug: priorseal-xyz-integration-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-integration-readiness-api-openapi.yml
- filename: priorseal-xyz-intents-api-openapi.yml
  format: yaml
  label: PriorSeal Intents API
  slug: priorseal-xyz-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-intents-api-openapi.yml
- filename: priorseal-xyz-observation-jobs-api-openapi.yml
  format: yaml
  label: PriorSeal Observation Jobs API
  slug: priorseal-xyz-observation-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-observation-jobs-api-openapi.yml
- filename: priorseal-xyz-receipts-api-openapi.yml
  format: yaml
  label: PriorSeal Receipts API
  slug: priorseal-xyz-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-receipts-api-openapi.yml
- filename: priorseal-xyz-version-api-openapi.yml
  format: yaml
  label: PriorSeal Version API
  slug: priorseal-xyz-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-version-api-openapi.yml
- filename: priorseal-xyz-well-known-api-openapi.yml
  format: yaml
  label: PriorSeal .well Known API
  slug: priorseal-xyz-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-well-known-api-openapi.yml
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
  domain: priorseal.xyz
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 18:22:29 2027 GMT
  host: priorseal.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PriorSeal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PriorSeal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PriorSeal
provider_slug: priorseal-xyz
slug: priorseal-xyz-domain-security
source_filename: priorseal-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: priorseal.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:22:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: priorseal.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/priorseal-xyz/security/priorseal-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Security
- Verification
- Decentralized
---
