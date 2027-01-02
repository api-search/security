---
api_specs:
- filename: companydata-dk-account-api-openapi.yml
  format: yaml
  label: companydata.dk Account API
  slug: companydata-dk-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-account-api-openapi.yml
- filename: companydata-dk-auditors-api-openapi.yml
  format: yaml
  label: companydata.dk Auditors API
  slug: companydata-dk-auditors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-auditors-api-openapi.yml
- filename: companydata-dk-companies-api-openapi.yml
  format: yaml
  label: companydata.dk Companies API
  slug: companydata-dk-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-companies-api-openapi.yml
- filename: companydata-dk-cvrapi-dk-compatibility-api-openapi.yml
  format: yaml
  label: companydata.dk cvrapi.dk compatibility API
  slug: companydata-dk-cvrapi-dk-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-cvrapi-dk-compatibility-api-openapi.yml
- filename: companydata-dk-e-invoicing-api-openapi.yml
  format: yaml
  label: companydata.dk E Invoicing API
  slug: companydata-dk-e-invoicing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-e-invoicing-api-openapi.yml
- filename: companydata-dk-legal-notices-api-openapi.yml
  format: yaml
  label: companydata.dk Legal notices API
  slug: companydata-dk-legal-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-legal-notices-api-openapi.yml
- filename: companydata-dk-participants-api-openapi.yml
  format: yaml
  label: companydata.dk Participants API
  slug: companydata-dk-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-participants-api-openapi.yml
- filename: companydata-dk-production-units-api-openapi.yml
  format: yaml
  label: companydata.dk Production Units API
  slug: companydata-dk-production-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-production-units-api-openapi.yml
- filename: companydata-dk-properties-api-openapi.yml
  format: yaml
  label: companydata.dk Properties API
  slug: companydata-dk-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-properties-api-openapi.yml
- filename: companydata-dk-reference-data-api-openapi.yml
  format: yaml
  label: companydata.dk Reference Data API
  slug: companydata-dk-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-reference-data-api-openapi.yml
- filename: companydata-dk-screening-api-openapi.yml
  format: yaml
  label: companydata.dk Screening API
  slug: companydata-dk-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-screening-api-openapi.yml
- filename: companydata-dk-webhooks-api-openapi.yml
  format: yaml
  label: companydata.dk Webhooks API
  slug: companydata-dk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-webhooks-api-openapi.yml
- filename: companydata-dk-working-lists-api-openapi.yml
  format: yaml
  label: companydata.dk Working Lists API
  slug: companydata-dk-working-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companydata-dk/openapi/companydata-dk-working-lists-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: companydata.dk
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 00:15:17 2027 GMT
  host: companydata.dk
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 00:15:17 2027 GMT
  host: api.companydata.dk
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: companydata.dk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for companydata.dk, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: companydata.dk
provider_slug: companydata-dk
slug: companydata-dk-domain-security
source_filename: companydata-dk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: companydata.dk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 00:15:17 2027 GMT\n  hsts: false\n- host: api.companydata.dk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 00:15:17 2027 GMT\n  hsts: null\ndomains:\n- domain: companydata.dk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/companydata-dk/security/companydata-dk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company Data
- Business Registry
- CVR
- Denmark
- Credit Scoring
- Financial Statements
- Lead Generation
- MCP
- REST API
---
