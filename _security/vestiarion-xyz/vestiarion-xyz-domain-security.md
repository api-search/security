---
api_specs:
- filename: vestiarion-xyz-counterparties-api-openapi.yml
  format: yaml
  label: Vestiarion Counterparties API
  slug: vestiarion-xyz-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-counterparties-api-openapi.yml
- filename: vestiarion-xyz-evidence-api-openapi.yml
  format: yaml
  label: Vestiarion Evidence API
  slug: vestiarion-xyz-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-evidence-api-openapi.yml
- filename: vestiarion-xyz-insights-api-openapi.yml
  format: yaml
  label: Vestiarion Insights API
  slug: vestiarion-xyz-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-insights-api-openapi.yml
- filename: vestiarion-xyz-ledger-api-openapi.yml
  format: yaml
  label: Vestiarion Ledger API
  slug: vestiarion-xyz-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-ledger-api-openapi.yml
- filename: vestiarion-xyz-milestones-api-openapi.yml
  format: yaml
  label: Vestiarion Milestones API
  slug: vestiarion-xyz-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-milestones-api-openapi.yml
- filename: vestiarion-xyz-payables-and-receivables-api-openapi.yml
  format: yaml
  label: Vestiarion Payables and receivables API
  slug: vestiarion-xyz-payables-and-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-payables-and-receivables-api-openapi.yml
- filename: vestiarion-xyz-treasury-api-openapi.yml
  format: yaml
  label: Vestiarion Treasury API
  slug: vestiarion-xyz-treasury-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-treasury-api-openapi.yml
- filename: vestiarion-xyz-workspace-api-openapi.yml
  format: yaml
  label: Vestiarion Workspace API
  slug: vestiarion-xyz-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-workspace-api-openapi.yml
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
  domain: vestiarion.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 02:36:30 2027 GMT
  host: vestiarion.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 00:55:01 2027 GMT
  host: www.vestiarion.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vestiarion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vestiarion, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vestiarion
provider_slug: vestiarion-xyz
slug: vestiarion-xyz-domain-security
source_filename: vestiarion-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vestiarion.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 02:36:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.vestiarion.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 00:55:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vestiarion.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vestiarion-xyz/security/vestiarion-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- AI Agents
- USDC
- Small Business
- Crypto Payments
---
