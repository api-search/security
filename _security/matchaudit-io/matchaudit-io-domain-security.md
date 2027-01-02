---
api_specs:
- filename: matchaudit-io-admin-api-openapi.yml
  format: yaml
  label: MatchAudit Admin API
  slug: matchaudit-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-admin-api-openapi.yml
- filename: matchaudit-io-analytics-api-openapi.yml
  format: yaml
  label: MatchAudit Analytics API
  slug: matchaudit-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-analytics-api-openapi.yml
- filename: matchaudit-io-audit-api-openapi.yml
  format: yaml
  label: MatchAudit Audit API
  slug: matchaudit-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-audit-api-openapi.yml
- filename: matchaudit-io-cases-api-openapi.yml
  format: yaml
  label: MatchAudit Cases API
  slug: matchaudit-io-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-cases-api-openapi.yml
- filename: matchaudit-io-core-api-openapi.yml
  format: yaml
  label: MatchAudit Core API
  slug: matchaudit-io-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-core-api-openapi.yml
- filename: matchaudit-io-cross-border-risk-api-openapi.yml
  format: yaml
  label: MatchAudit Cross-Border Risk API
  slug: matchaudit-io-cross-border-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-cross-border-risk-api-openapi.yml
- filename: matchaudit-io-directory-api-openapi.yml
  format: yaml
  label: MatchAudit Directory API
  slug: matchaudit-io-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-directory-api-openapi.yml
- filename: matchaudit-io-export-api-openapi.yml
  format: yaml
  label: MatchAudit Export API
  slug: matchaudit-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-export-api-openapi.yml
- filename: matchaudit-io-integrations-api-openapi.yml
  format: yaml
  label: MatchAudit Integrations API
  slug: matchaudit-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-integrations-api-openapi.yml
- filename: matchaudit-io-ownership-api-openapi.yml
  format: yaml
  label: MatchAudit Ownership API
  slug: matchaudit-io-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-ownership-api-openapi.yml
- filename: matchaudit-io-rescreen-api-openapi.yml
  format: yaml
  label: MatchAudit Rescreen API
  slug: matchaudit-io-rescreen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-rescreen-api-openapi.yml
- filename: matchaudit-io-sanctions-api-api-openapi.yml
  format: yaml
  label: MatchAudit Sanctions API
  slug: matchaudit-io-sanctions-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-sanctions-api-api-openapi.yml
- filename: matchaudit-io-screening-api-openapi.yml
  format: yaml
  label: MatchAudit Screening API
  slug: matchaudit-io-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-screening-api-openapi.yml
- filename: matchaudit-io-teams-api-openapi.yml
  format: yaml
  label: MatchAudit Teams API
  slug: matchaudit-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-teams-api-openapi.yml
- filename: matchaudit-io-usage-billing-api-openapi.yml
  format: yaml
  label: MatchAudit Usage & Billing API
  slug: matchaudit-io-usage-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-usage-billing-api-openapi.yml
- filename: matchaudit-io-webhooks-api-openapi.yml
  format: yaml
  label: MatchAudit Webhooks API
  slug: matchaudit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matchaudit-io/openapi/matchaudit-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: matchaudit.io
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
- cert_expires: Mar 19 16:20:02 2027 GMT
  host: matchaudit.io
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
name: MatchAudit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MatchAudit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MatchAudit
provider_slug: matchaudit-io
slug: matchaudit-io-domain-security
source_filename: matchaudit-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: matchaudit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 16:20:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: matchaudit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/matchaudit-io/security/matchaudit-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sanctions Screening
- Compliance
- KYC
- Restricted Party Screening
- Fintech
- MCP
- RegTech
---
