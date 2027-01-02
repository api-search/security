---
api_specs:
- filename: aspern-org-account-api-openapi.yml
  format: yaml
  label: ASPERN Account API
  slug: aspern-org-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-account-api-openapi.yml
- filename: aspern-org-agents-api-openapi.yml
  format: yaml
  label: ASPERN Agents API
  slug: aspern-org-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-agents-api-openapi.yml
- filename: aspern-org-alerts-api-openapi.yml
  format: yaml
  label: ASPERN Alerts API
  slug: aspern-org-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-alerts-api-openapi.yml
- filename: aspern-org-attestation-api-openapi.yml
  format: yaml
  label: ASPERN Attestation API
  slug: aspern-org-attestation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-attestation-api-openapi.yml
- filename: aspern-org-capital-api-openapi.yml
  format: yaml
  label: ASPERN Capital API
  slug: aspern-org-capital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-capital-api-openapi.yml
- filename: aspern-org-commerce-api-openapi.yml
  format: yaml
  label: ASPERN Commerce API
  slug: aspern-org-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-commerce-api-openapi.yml
- filename: aspern-org-crowding-api-openapi.yml
  format: yaml
  label: ASPERN Crowding API
  slug: aspern-org-crowding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-crowding-api-openapi.yml
- filename: aspern-org-history-api-openapi.yml
  format: yaml
  label: ASPERN History API
  slug: aspern-org-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-history-api-openapi.yml
- filename: aspern-org-judgement-api-openapi.yml
  format: yaml
  label: ASPERN Judgement API
  slug: aspern-org-judgement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-judgement-api-openapi.yml
- filename: aspern-org-market-api-openapi.yml
  format: yaml
  label: ASPERN Market API
  slug: aspern-org-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-market-api-openapi.yml
- filename: aspern-org-ratings-api-openapi.yml
  format: yaml
  label: ASPERN Ratings API
  slug: aspern-org-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-ratings-api-openapi.yml
- filename: aspern-org-record-api-openapi.yml
  format: yaml
  label: ASPERN Record API
  slug: aspern-org-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-record-api-openapi.yml
- filename: aspern-org-reference-api-openapi.yml
  format: yaml
  label: ASPERN Reference API
  slug: aspern-org-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-reference-api-openapi.yml
- filename: aspern-org-risk-api-openapi.yml
  format: yaml
  label: ASPERN Risk API
  slug: aspern-org-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspern-org/openapi/aspern-org-risk-api-openapi.yml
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
  domain: aspern.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 15:25:48 2027 GMT
  host: aspern.org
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
name: ASPERN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ASPERN, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ASPERN
provider_slug: aspern-org
slug: aspern-org-domain-security
source_filename: aspern-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aspern.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 15:25:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aspern.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aspern-org/security/aspern-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Blockchain
- Artificial Intelligence
- Data
- Intelligence
---
