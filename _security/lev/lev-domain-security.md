---
api_specs:
- filename: lev-account-team-api-openapi.yml
  format: yaml
  label: Lev Account & Team API
  slug: lev-account-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-account-team-api-openapi.yml
- filename: lev-api-keys-api-openapi.yml
  format: yaml
  label: Lev API Keys API
  slug: lev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-api-keys-api-openapi.yml
- filename: lev-billing-api-openapi.yml
  format: yaml
  label: Lev Billing API
  slug: lev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-billing-api-openapi.yml
- filename: lev-companies-api-openapi.yml
  format: yaml
  label: Lev Companies API
  slug: lev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-companies-api-openapi.yml
- filename: lev-contacts-api-openapi.yml
  format: yaml
  label: Lev Contacts API
  slug: lev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-contacts-api-openapi.yml
- filename: lev-deal-financials-api-openapi.yml
  format: yaml
  label: Lev Deal Financials API
  slug: lev-deal-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-deal-financials-api-openapi.yml
- filename: lev-deal-properties-api-openapi.yml
  format: yaml
  label: Lev Deal Properties API
  slug: lev-deal-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-deal-properties-api-openapi.yml
- filename: lev-deal-team-api-openapi.yml
  format: yaml
  label: Lev Deal Team API
  slug: lev-deal-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-deal-team-api-openapi.yml
- filename: lev-deals-api-openapi.yml
  format: yaml
  label: Lev Deals API
  slug: lev-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-deals-api-openapi.yml
- filename: lev-lender-directory-api-openapi.yml
  format: yaml
  label: Lev Lender Directory API
  slug: lev-lender-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-lender-directory-api-openapi.yml
- filename: lev-lev-api-documentation-api-openapi.yml
  format: yaml
  label: Lev API Documentation API
  slug: lev-lev-api-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-lev-api-documentation-api-openapi.yml
- filename: lev-market-data-api-openapi.yml
  format: yaml
  label: Lev Market Data API
  slug: lev-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-market-data-api-openapi.yml
- filename: lev-pipelines-api-openapi.yml
  format: yaml
  label: Lev Pipelines API
  slug: lev-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-pipelines-api-openapi.yml
- filename: lev-placements-api-openapi.yml
  format: yaml
  label: Lev Placements API
  slug: lev-placements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-placements-api-openapi.yml
- filename: lev-quickstart-api-openapi.yml
  format: yaml
  label: Lev Quickstart API
  slug: lev-quickstart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-quickstart-api-openapi.yml
- filename: lev-term-sheets-api-openapi.yml
  format: yaml
  label: Lev Term Sheets API
  slug: lev-term-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-term-sheets-api-openapi.yml
- filename: lev-index-api-openapi.yml
  format: yaml
  label: Lev Index entities API
  slug: lev-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-index-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lev.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  3 09:00:34 2027 GMT
  host: www.lev.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: api.lev.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lev
provider_slug: lev
slug: lev-domain-security
source_filename: lev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lev.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:00:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lev.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lev.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lev/security/lev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Commercial Real Estate
- Real Estate
- PropTech
- CRE Financing
- Lending
- CRM
- Artificial Intelligence
- AI Agents
- Deal Management
- Market Data
- Documents
---
